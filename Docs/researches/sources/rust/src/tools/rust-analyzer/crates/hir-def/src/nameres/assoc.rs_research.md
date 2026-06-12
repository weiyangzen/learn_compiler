# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/assoc.rs

## Purpose

`nameres/assoc.rs` collects associated items for traits and impls, including associated functions, associated consts, associated type aliases, and macro-expanded associated items. It provides salsa-tracked query results used by later HIR and type analysis without requiring the main module-level `DefMap` collector to own all associated item expansion.

## Important APIs and Data Structures

- `TraitItems` contains named `AssocItemId` entries and a compact list of associated macro calls.
- `TraitItems::query`, `TraitItems::query_with_diagnostics`, `associated_types`, `associated_type_by_name`, `method_by_name`, `assoc_item_by_name`, and `macro_calls` expose trait associated items.
- `ImplItems::of` returns collected impl items plus `DefDiagnostics`; `ImplItems::macro_calls` exposes macro call ids.
- `AssocItemCollector` stores database handles, module/local def maps, AST/span maps, cfg options, current file, diagnostics, recursion depth, collected items, and macro calls.

## Control Flow

Trait and impl queries look up the owning module and AST id, create an `AssocItemCollector`, and walk the `assoc_item_list`. For each item, the collector lowers attributes and cfg, resolves attribute macros through `DefMap::resolve_attr_macro`, recurses into attribute macro output when needed, and otherwise records concrete associated items by interning `FunctionLoc`, `TypeAliasLoc`, or `ConstLoc`.

Associated macro calls are resolved with `macro_call_as_call_id` using normal module path resolution constrained to bang macros. Successful macro expansions are parsed as macro items and recursively collected with temporary file/span map state. Recursion is bounded by the def map's macro recursion limit.

## Dependencies

The file depends on `hir_expand` macro ids and expansion kinds, `cfg::CfgOptions`, `syntax` associated item AST nodes, `span::AstIdMap`, `SpanMap`, `AttrsOrCfg`, `macro_call_as_call_id`, `DefMap`, `LocalDefMap`, `ResolvedAttr`, `DefDiagnostic`, and item interning locations for functions, consts, and type aliases.

## Integration Points

Trait and impl associated item queries feed method lookup, associated type lookup, diagnostics, and macro-call tracking for downstream HIR. They also reuse `nameres/attr_resolution.rs` so attribute macro behavior for associated items stays aligned with item-level attribute macro resolution where possible.

## Risks

Associated item macro expansion can cycle or recurse deeply; the file relies on the def map recursion limit and manual state restoration around macro files. Attribute macro handling deliberately skips expansion when a proc macro has no working expander, matching module-level collection. Trait aliases currently return an empty item set, so trait-alias support would require new logic.

## Test and Build Signals

Relevant signals are passing `hir-def` and higher-level HIR tests for trait methods, impl methods, associated types, associated consts, associated item macros, cfg-disabled associated items, and attribute macro diagnostics. A regression would often appear as missing methods/types in completion, goto, or type checking rather than as a direct compile error in this file.
