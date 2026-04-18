# Tree-Sitter Extraction Proposal

**Author:** Audit by Claude Code, 2026-04-18  
**Status:** Draft — pending Adam's review of open questions  
**Scope:** TypeScript/TSX extractor improvements; tree-sitter only; no language-server integration

---

## 1. Current Pipeline Architecture

### Entry Points and File Map

| File | Role |
|------|------|
| `src/pipeline/pass_definitions.c` | Pipeline entry: reads source files, calls `cbm_extract_file()`, creates graph nodes/edges |
| `internal/cbm/extract_defs.c` | Core definition extractor: `walk_defs` → `extract_func_def` / `extract_class_def` |
| `internal/cbm/lang_specs.c` | Per-language grammar node type arrays (the spec table) |
| `internal/cbm/lang_specs.h` | `CBMLangSpec` struct definition |
| `internal/cbm/cbm.h` | All extraction structs (`CBMDefinition`, `CBMFileResult`, `CBMExtractCtx`) |
| `src/pipeline/pass_definitions.c` → `build_def_props()` | Serializes `CBMDefinition` → `properties_json` string |
| `src/store/store.c` → `cbm_store_get_schema()` | Introspects live DB for property key lists |
| `src/mcp/mcp.c` → `handle_get_graph_schema()` | MCP tool that surfaces schema to agents |

### Seven-Pass Pipeline

```
Structure pass   → create Project/Folder/File/Package nodes
Definitions pass → extract Function/Class/Interface/Type/Variable nodes + DEFINES edges
Imports pass     → create IMPORTS edges
Calls pass       → resolve calls → CALLS edges (confidence-scored)
Usages pass      → TYPE_REF, THROW, ENV_ACCESS, READWRITE edges
Semantic pass    → INHERITS, DECORATES, IMPLEMENTS edges
Post-passes      → Tests, similarity, semantic embeddings, git history, communities
```

### Function Node Extraction — End-to-End

**Language spec** (`lang_specs.c:738`): The TypeScript row sets `ts_field_types = empty_types` — the root cause of Gap 1.

```c
{CBM_LANG_TYPESCRIPT, ts_func_types, ts_class_types, empty_types, js_module_types, ...}
//                                                    ^^^^^^^^^^^
//                                                    field_node_types — EMPTY (Gap 1)
```

**AST walk** (`extract_defs.c:walk_defs`): Iterative stack walk, calls `extract_func_def()` for each node matching `spec->function_node_types`.

**Property extraction** (`extract_func_def`): `name`, `qualified_name`, `signature`, `param_names/types`, `return_type`, `complexity`, `docstring`.

**Fingerprints** (`compute_fingerprint`):
- `fp` — MinHash of AST node-type trigrams (64 × uint32, hex-encoded, 512 chars)
- `sp` — AST structural profile (25 uint16 integers: branching counts, nesting depth, Halstead metrics)
- `bt` — unique body identifier tokens (space-separated, max 40 identifiers)

**Serialization** (`build_def_props`): All fields written as `properties_json` via `append_json_string`/`append_json_str_array`. The `fp`/`sp`/`bt` fields are appended last.

**Storage**: `cbm_gbuf_upsert_node()` → in-memory graph buffer → `cbm_gbuf_dump_to_sqlite()` → SQLite `nodes` table.

### Interface/Class Node Extraction Path

`extract_class_def()` is called for any node in `spec->class_node_types`. For TypeScript:
```c
ts_class_types[] = {"class_declaration", "class", "abstract_class_declaration",
                    "enum_declaration", "interface_declaration",
                    "type_alias_declaration", "internal_module", NULL}
```

`class_label_for_kind()` maps: `interface_declaration` → `"Interface"`, `type_alias_declaration` → `"Type"`.

After creating the node, `extract_class_def()` calls:
1. `extract_class_methods()` — walks body for function-typed children
2. `extract_class_fields()` — walks body for `spec->field_node_types` children (**no-op for TypeScript** since `ts_field_types = empty_types`)
3. `extract_class_variables()` — walks body for `spec->variable_node_types` children

**Known gap in current interface extraction:** `method_signature` is absent from `ts_func_types` (confirmed by reading `lang_specs.c:125–131`). `extract_class_methods()` therefore silently drops interface method declarations (e.g., `findById(id: number): T`). Only `function_signature` is listed, which matches standalone declarations, not interface members.

### Persistence and Schema Discovery

SQLite `nodes` table: `id, project, label, name, qualified_name, file_path, start_line, end_line, properties_json`

`get_graph_schema` introspects the live DB via `json_each(properties_json)` — it reports whatever JSON keys happen to exist in the data. **No descriptions are stored anywhere.** This is why `bt`, `sp`, `fp` appear as raw opaque keys.

---

## 2. Explicit Out-of-Scope

The following were considered and rejected as exceeding "another extractor pass" scale:

| Item | Reason excluded |
|------|----------------|
| TypeScript language server (tsserver) integration | Multi-week project; requires process management and IPC. |
| Symbol resolution / type inference across files | Requires semantic analysis layer (LSP or full type checker). CBM already does this for Go/C/C++ — extending to TypeScript is a separate multi-week effort. |
| `UNION_MEMBER` edges with cross-file resolution (Gap 2b) | Bounded effort but requires a resolver pass + registry integration. Listed as a follow-on to Gap 2a, not in the initial plan. |
| Exhaustiveness checking (does a switch cover all union members) | Requires joining union members + switch cases across files. |
| Call graph improvements for TypeScript (method dispatch) | Would need LSP-style type inference. |
| `SWITCHES_ON` edges with type information | Requires knowing the type of the switched variable. In scope only as a property array without type info. |

---

## 3. Per-Gap Analysis

### Gap 1: Interface/Type Fields as First-Class Structure

**Problem:** Interface nodes have no `fields` property. Can't query "interfaces with 3+ optional fields" or "interfaces containing a field of type X".

#### Grammar Node Verification

The vendored TypeScript grammar (`internal/cbm/vendored/grammars/typescript/parser.c`) confirms:
- `property_signature` (sym = 339): has named field `name` (field id 25) and named field `type` (field id 37), plus optional `"?"` literal token child
- `index_signature` (sym = 345): `[key: K]: V` patterns
- `optional_type` (sym = 310): unrelated — this is `string?` in tuple contexts, not property optionality

The `"?"` optional marker in `foo?: string` appears as a direct `"?"` literal token child of `property_signature`, not a named field. Optionality is detected by iterating raw children for a `"?"` token.

**Confirmed by code:** `find_class_body()` (`extract_defs.c:1899`) tries `"body"` as a named field first. TypeScript's `interface_declaration` has a `body` field that returns an `object_type` node. Field-name lookup succeeds — no `object_type` fallback in `body_types[]` is needed. `extract_class_fields()` then calls `ts_node_named_child()` to iterate `object_type`'s children, which is correct: `property_signature` nodes are named children.

#### Plug-In Points

**File:** `internal/cbm/lang_specs.c` (~line 739)  
**Change 1:** Replace `empty_types` with a new array in the TypeScript and TSX spec entries:
```c
static const char *ts_field_types[] = {"property_signature", NULL};
// Replace empty_types with ts_field_types in both CBM_LANG_TYPESCRIPT and CBM_LANG_TSX rows
```

**File:** `internal/cbm/extract_defs.c` — `extract_class_fields()` (~line 3183)  
**Change 2 (optional):** Add `is_optional` detection after extracting name/type:
```c
bool is_optional = false;
uint32_t nc = ts_node_child_count(child); // raw children, not named
for (uint32_t j = 0; j < nc; j++) {
    if (strcmp(ts_node_type(ts_node_child(child, j)), "?") == 0) {
        is_optional = true;
        break;
    }
}
```
`is_optional` needs a new field on `CBMDefinition` and a corresponding entry in `build_def_props()`.

**Implementer note:** `extract_class_fields()` already uses `ts_node_named_child_count()` / `ts_node_named_child()` for the outer loop over body children — this is correct. The `"?"` token check inside `property_signature` must use `ts_node_child_count()` / `ts_node_child()` (raw, not named) since `"?"` is an unnamed token.

#### New Graph Node Label or Edge Type
None. Existing `Field` label covers containment. `is_optional` is a new boolean property on `Field` nodes (see OQ-2 for label vs property tradeoff).

#### Estimated Effort
**4–6 hours**
- 1h: Add `ts_field_types` array + update lang_specs.c for TS and TSX
- 1h: Add `is_optional` detection + new `CBMDefinition` field + `build_def_props()` entry
- 1–2h: Write `tests/test_extraction.c` test cases for interface fields

#### Expected Agent Value
High. Enables: "find all interfaces with optional fields", "find all functions taking a parameter whose type has 3+ required fields". Currently impossible via graph query.

---

### Gap 2: Union Type Members

**Problem:** For `type X = A | B | C`, the graph has a Type node for X but no edges or properties connecting X to A, B, C.

#### Grammar Node Verification

From the vendored grammar:
- `union_type` (sym = 349): named, visible. Children are member types separated by `|` literal tokens.
- `literal_type` (sym = 330): a string/number/boolean literal used as a type
- `predefined_type` (sym = 335): `string`, `number`, `boolean`, `any`, `void`, `never`
- `type_identifier`: bare type names like `Circle`, `Square`

For `type Shape = Circle | Square`, the `type_alias_declaration`'s `type` field is a `union_type` with named children `type_identifier("Circle")` and `type_identifier("Square")`.  
For `type Dir = "left" | "right"`, union children are `literal_type` nodes wrapping `string` nodes.

#### Plug-In Points

**File:** `internal/cbm/extract_defs.c` — `extract_class_def()` (line 1811)

After the class def node is pushed, add a block for `type_alias_declaration`:
```c
if (strcmp(kind, "type_alias_declaration") == 0) {
    TSNode type_field = ts_node_child_by_field_name(node, TS_FIELD("type"));
    if (!ts_node_is_null(type_field) && strcmp(ts_node_type(type_field), "union_type") == 0) {
        extract_union_members(ctx, type_field, class_qn); // new helper
    }
}
```

Two options for storing the result:

**Option A (properties-only):** Collect member names into a `const char **union_members` field on `CBMDefinition`. Serialize as `"union_members":["A","B","C"]` in `build_def_props()`. Queryable as a property filter; no graph traversal.

**Option B (edges — follow-on):** Emit `UNION_MEMBER` edges from the Type node to each member's node. Requires a post-definition enrichment pass (similar to `pass_semantic.c`) since member types may not exist as nodes at emit time.

**Recommendation:** Option A in the initial pass; Option B as a follow-on if graph traversal of union membership is needed (see OQ-3).

#### New Graph Node Label or Edge Type
- Option A: none (`union_members` property on Type nodes)
- Option B: new `UNION_MEMBER` edge type (Type → Type)

#### Estimated Effort
- **Option A: 4–6 hours** (new helper, CBMDefinition field, serialization, test)
- **Option B: 1.5–2 days** (enrichment pass, registry lookups, test)

#### Expected Agent Value
Medium-high. "Find all union types with 5+ members" and "is this union literal-only or structural?" become property queries. Discriminated union detection (members sharing a `kind` field) requires additional analysis but is enabled by member data.

---

### Gap 3: Switch Discriminant Tracking + `has_default_branch`

**Problem:** No way to query "functions that switch on `X.kind`". No signal for "switch is missing a default branch".

#### Grammar Node Verification

`switch_statement` (sym = 189): confirmed. Fields:
- `value`: the expression switched on (`member_expression`, `identifier`, or call expression)
- `body`: `switch_body` containing `switch_case` / `default_clause` children

`member_expression` for `event.kind`: `object` field = `event`, `property` field = `kind`.

Note: `default_clause` is NOT in `js_branch_types` (which includes `switch_statement` and `case_clause`) — it is intentionally excluded from complexity counting. A new scan is required; this cannot piggyback on `cbm_count_branching()`.

#### Plug-In Point

**File:** `internal/cbm/extract_defs.c` — new helper called from `extract_func_def()`

```c
// New helper: scan_switch_info(func_body, ...) → fills discriminant array + has_default flag
// For each switch_statement in body:
//   value = ts_node_child_by_field_name(switch_node, "value")
//   if kind == "member_expression": extract full text (e.g., "event.kind")
//   scan switch_body children for default_clause → set has_default_branch
```

Store as:
- `"switch_discriminants":["event.kind","action.type"]` on Function nodes (string array property)
- `"has_default_branch":true` on Function nodes (boolean property)

A `SWITCHES_ON` edge (Function → Type) is deferred — it requires knowing the variable's type, which is out of scope.

New fields on `CBMDefinition`: `const char **switch_discriminants` + `bool has_default_branch`.

#### New Graph Node Label or Edge Type
None (property-array approach only).

#### Estimated Effort
**5–7 hours**
- 2h: `scan_switch_info()` helper (member expression extraction + default_clause detection)
- 1h: New `CBMDefinition` fields + `build_def_props()` entries
- 1–2h: Tests
- 1h: Integration with `extract_func_def()` call site

#### Expected Agent Value
Medium. "Find all functions that switch on `.kind`" and "find all switch statements missing a default branch" become graph queries. Particularly valuable in TypeScript codebases with discriminated union patterns.

---

### Gap 4: Lint-Style Signals — `uses_any` and `has_exhaustiveness_guard`

**Problem:** No `uses_any`, no `has_exhaustiveness_guard`. (`has_default_branch` is covered in Gap 3.)

#### Grammar Node Verification

- **`uses_any`**: `predefined_type` (sym = 335) nodes with text `any` appear in type annotations on parameters, return types, and variable declarations.
- **`has_exhaustiveness_guard`**: Two heuristics — (a) return type is `"never"` (a `predefined_type` with text `never`); (b) last statement in body is a `throw_statement`.

#### Plug-In Point

**File:** `internal/cbm/extract_defs.c` — `extract_func_def()`, after existing property extraction

**`uses_any` (zero AST cost):** Post-process already-extracted strings. Scan `param_types[]` and `return_type` for `"any"` as a word boundary. No additional AST traversal needed:
```c
bool uses_any = false;
if (def.return_type && strstr(def.return_type, "any")) uses_any = true;
for (int i = 0; !uses_any && def.param_types && def.param_types[i]; i++) {
    if (strstr(def.param_types[i], "any")) uses_any = true;
}
```

**`has_exhaustiveness_guard`:** Two checks after existing extraction:
1. `def.return_type && strcmp(def.return_type, "never") == 0` — free, uses already-extracted return type
2. Check last named child of function body for `throw_statement` kind — one O(1) child lookup

New fields on `CBMDefinition`: `bool uses_any`, `bool has_exhaustiveness_guard`.

#### New Graph Node Label or Edge Type
None. Two new boolean properties on Function/Method nodes.

#### Estimated Effort
**3–4 hours**
- `uses_any`: 1h (string scan + CBMDefinition field + serialization)
- `has_exhaustiveness_guard`: 2h (return type check + throw detection + serialization)
- 1h: Tests

#### Expected Agent Value
High. "Find all exported functions with `any` in their signatures" is currently a grep. With this signal: `MATCH (f:Function) WHERE f.uses_any = true AND f.is_exported = true`. Same for exhaustiveness guards during type-safety audits.

---

### Gap 5: Schema Documentation (`bt`, `sp`, `fp`)

**Problem:** `get_graph_schema` surfaces `bt`, `sp`, `fp` as undocumented property names. Agents cannot interpret them.

#### Root Cause

`cbm_store_get_schema()` (`src/store/store.c:2729`) discovers property keys by running `json_each(properties_json)` against the live SQLite DB — raw key names only, no descriptions. See §1 for definitions of `fp`, `sp`, and `bt`. All three are internal similarity-computation signals; `bt` (body tokens) is the only one marginally useful to agents directly.

#### Plug-In Point

**File:** `src/mcp/mcp.c` — `handle_get_graph_schema()` (line ~974)

Add a static lookup table of known property descriptions, then attach descriptions to the schema response JSON alongside each property name:
```c
static const struct { const char *key; const char *desc; } prop_descriptions[] = {
    {"fp",  "MinHash fingerprint (hex) — internal, used for SIMILAR_TO edge generation"},
    {"sp",  "AST structural profile (25 integers) — internal, branching/nesting metrics"},
    {"bt",  "Body tokens — space-separated unique identifiers from function/method body"},
    {"complexity", "Cyclomatic complexity (branch count)"},
    {"is_optional", "True if interface field is marked optional (?)"},
    {"union_members", "Array of member type names for union type aliases"},
    {"switch_discriminants", "Array of expressions this function switches on (e.g. event.kind)"},
    {"uses_any", "True if function signature uses TypeScript `any` type"},
    {"has_default_branch", "True if function contains a switch with a default clause"},
    {"has_exhaustiveness_guard", "True if function returns never or throws at exhaustion point"},
    {NULL, NULL}
};
```

**Note:** There is no `tests/test_mcp.c` in the test suite. Schema response format changes should be covered in `tests/test_store_search.c` or a new integration test fixture.

#### New Graph Node Label or Edge Type
None.

#### Estimated Effort
**2–3 hours** — but see OQ-5: if Adam wants `bt`/`sp`/`fp` hidden from agents rather than documented, the work is filter logic in `mcp.c` and `store.c` instead.

#### Expected Agent Value
Medium. Eliminates agent confusion on schema output. Should ship regardless of other gaps since it also documents existing properties like `complexity`.

---

## 4. Ordered Implementation Plan

Ordered by value × (1/effort), highest first. Dependencies noted.

| Priority | Gap | Item | Effort | Notes |
|----------|-----|------|--------|-------|
| 1 | Gap 5 | Schema property descriptions | 2–3h | **Blocked by OQ-5** (document vs. hide). Independent otherwise. |
| 2 | Gap 4 | `uses_any` signal | 1h | Independent. Zero AST overhead. |
| 3 | Gap 1 | Interface fields via `property_signature` | 4–6h | Independent. See OQ-2 for `is_optional` design choice. |
| 4 | Gap 3 | `switch_discriminants` + `has_default_branch` (single pass) | 5–7h | Independent. Do together — same body traversal. |
| 5 | Gap 4 | `has_exhaustiveness_guard` | 2h | Independent, but shares body traversal with Gap 3 if done together. |
| 6 | Gap 2a | Union members as property array | 4–6h | Independent. |
| 7 | Gap 1 (opt) | `is_optional` on Field nodes | 2h | Depends on Gap 1 base (priority 3). |
| 8 | Gap 2b | `UNION_MEMBER` edges (enrichment pass) | 1.5–2d | Depends on Gap 2a. Needs registry integration. Likely separate PR. |

**Items that can ship independently:** Gaps 5, 4a, 1, 3+4b, 4c, 2a.

**Items with dependencies:** `is_optional` (→ Gap 1 base), Gap 2b (→ Gap 2a), Gap 4c shares a body traversal with Gap 3 if combined.

### Fork/Upstream Compatibility

Adam's fork (`Kagin007/codebase-memory-mcp`) is **2 commits ahead** of upstream (`DeusData/codebase-memory-mcp`): PR #1 adds temporal properties to `FILE_CHANGES_WITH` edges and `File` nodes. All proposed changes here are additive to the extractor layer and do not conflict with that PR. The temporal PR should be submitted upstream first to avoid rebasing friction.

---

## 5. Open Questions for Adam

**OQ-1 [Gap 1 — DESIGN]: Should `is_optional` live on Field nodes or get a separate label?**

Option A: `is_optional: true` property on the existing `Field` label. Consistent with `is_exported`, `is_test`. Query: `MATCH (i:Interface)-[:DEFINES_METHOD]->(f:Field) WHERE f.is_optional = true`.

Option B: New label `OptionalField`. Enables label-only filtering. Adds a new label to the schema. Query: `MATCH (i:Interface)-[:DEFINES_METHOD]->(f:OptionalField)`.

**Recommendation:** Option A — consistent with existing boolean property patterns. Which do you prefer?

**OQ-2 [Gap 2 — DESIGN]: Property array vs. edges for union members?**

Option A: `union_members: ["A","B","C"]` as a JSON array on Type nodes. One-pass, no cross-file dep. Not graph-traversable.

Option B: `UNION_MEMBER` edges from Type → each member Type. Enables graph traversal ("find all types that appear as a union member of X"). Requires enrichment pass; multi-file members may not resolve.

Is Option A alone sufficient for your use cases, or do you need graph-traversal of union membership?

**OQ-3 [Gap 3 — SCOPE]: Switch discriminants — how deep?**

- `switch (event.kind)` → `"event.kind"` — straightforward.
- `switch (event.payload.kind)` → `"event.payload.kind"` or just `"kind"`?
- `switch (getType(event))` — skip (function call, no useful property name)?

**Recommendation:** Record the full member-expression text (`"event.payload.kind"`); skip non-member-expression discriminants (bare identifiers and function calls). Does that match what your agent queries need?

**OQ-4 [Gap 5 — SCOPE]: Should `bt`, `sp`, `fp` be visible to agents at all?**

These are internal similarity-computation signals not meaningful for structural queries. Three options:
- **Keep and document** (as described in Gap 5)
- **Exclude from schema response** — suppress from `get_graph_schema` listings; still in DB
- **Strip from query results** — omit from `properties_json` returned by `query_graph` / `search_graph`

This choice determines what Gap 5 actually implements. **Blocking question for Priority 1.**

**OQ-5 [UPSTREAM]: Should these changes target upstream or stay fork-only?**

All proposed changes are orthogonal to the temporal-properties PR. Should they wait for that PR to land upstream first? This affects commit structure and whether tests must match upstream CI.

**OQ-6 [Gap 1 — GRAMMAR DETAIL]: Should `method_signature` be added to `ts_func_types`?**

Interface method declarations (`findById(id: number): T`) use the `method_signature` grammar node, which is absent from `ts_func_types`. They are currently silently dropped — not extracted as Method nodes. Adding `"method_signature"` to `ts_func_types` would fix this. The trade-off: `method_signature` nodes appear only inside interface bodies, not in class bodies, so the change would only affect interface method extraction.

Should interface method signatures be extracted as Method nodes? Or is the current behavior (interface methods not extracted) acceptable?

---

*This document is an audit + proposal only. No code changes have been made. Adam's review of these open questions should precede any implementation.*
