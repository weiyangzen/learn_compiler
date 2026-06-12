# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/hygiene.rs

## Purpose
This file implements macro hygiene context manipulation for `hir-expand`. It applies expansion marks with def-site, call-site, or mixed-site transparency and mirrors Rust's hierarchy of expansion order, macro definitions, and call sites.

## Important APIs/Data Structures
- `span_with_def_site_ctxt` applies an opaque mark, modeling def-site hygiene.
- `span_with_call_site_ctxt` applies a transparent mark, modeling call-site hygiene.
- `span_with_mixed_site_ctxt` applies a semi-opaque mark, modeling mixed-site hygiene.
- `apply_mark` is the main context-marking function used by declarative macro expansion.
- `apply_mark_internal` constructs new `SyntaxContext` values and maintains cached opaque and opaque-plus-semiopaque normalized contexts.
- `Transparency` is re-exported from the `span` crate.

## Control Flow
The public span helpers delegate to `span_with_ctxt_from_mark`, which starts from a root context for the chosen edition and calls `apply_mark`. Opaque marks are applied directly. Transparent and semi-opaque marks first inspect the macro call site's context, normalizing it either to macro-rules or macros 2.0 behavior. If the normalized call-site context is non-root, existing marks from the token context are replayed onto that call-site context before applying the new mark; this handles legacy macro invocations inside macros 2.0 definitions. `apply_mark_internal` creates new `SyntaxContext` layers for opaque, semi-opaque, and full context views.

## Dependencies
The file depends on `span::{Edition, MacroCallId, Span, SyntaxContext, Transparency}` and local `ExpandDatabase` so syntax contexts can query macro call locations and normalize against database-stored expansion data.

## Integration Points
`declarative.rs` calls `apply_mark` during MBE expansion, using the macro's recorded transparency. `builtin/derive_macro.rs` and `builtin/fn_macro.rs` use the public span helpers for generated builtin tokens. `db.rs` supplies def/call/mixed-site spans to proc macro expanders. All later name resolution and source mapping behavior depends on these syntax contexts being correct.

## Risks
Hygiene bugs are difficult to localize because they surface as wrong name resolution in expanded code. The interaction between macros 1.0 and macros 2.0 requires special replay of marks; simplifying it could break legacy interactions. The cached opaque and semi-opaque context construction must preserve normalization invariants. Edition choice is embedded into new contexts, so callers must pass the correct definition or call-site edition.

## Test/Build Signals
There are no local tests. Relevant validation comes from rust-analyzer hygiene and macro resolution tests, especially transparent/semiopaque/opaque macros, nested expansions, macros 1.0 inside macros 2.0, proc macro span behavior, and edition-sensitive expansions. Compile-time checks cover span API compatibility.
