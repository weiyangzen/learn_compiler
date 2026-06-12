# Research: sources/rust-clippy/clippy_lints/src/index_refutable_slice.rs

## Purpose
`index_refutable_slice.rs` implements the `INDEX_REFUTABLE_SLICE` pedantic lint. It finds `if let` slice bindings that are only used for immutable constant indexing and suggests destructuring the slice in the pattern instead.

## Important APIs/data structures
`IndexRefutableSlice` stores `max_suggested_slice` and `msrv`. `SliceLintInformation` tracks the binding ident, whether bound elements need `ref`, pattern spans, and indexed uses. `SliceIndexLintingVisitor` walks the `if` body to validate and collect index uses.

## Control flow
`check_expr` recognizes `IfLet::hir`, skips expansions and allowed lint scopes, finds slice-like bindings in the pattern, filters them by body usage, checks the slice-pattern MSRV, and emits one multipart suggestion per lintable binding. `find_slice_values` records non-mutable bindings whose peeled type supports indexing. `filter_lintable_slices` walks the then-expression. The visitor keeps a binding only if every use is immutable address-of a constant index below the configured maximum; other uses remove it.

## Dependencies
The lint depends on `clippy_utils::higher::IfLet`, const evaluation, MSRV gates for slice patterns, HIR visitors, type copy checks, and indexed map/set types from rustc data structures.

## Integration points
`lib.rs` registers it as a late pass through `IndexRefutableSlice::new(conf)`. It complements `indexing_slicing` by producing a more structural alternative for a narrow `if let` pattern case.

## Risks
The lint is intentionally limited to immutable `if let` access and may miss equivalent `match` or mutable cases. Suggestion correctness depends on preserving binding modes and recognizing only safe read uses. Very large indexes are capped by config to avoid unwieldy patterns.

## Test/build signals
Tests should cover copy and non-copy element bindings, multiple indexes, rejected non-index uses, mutable/ref patterns, MSRV gating, max suggested length, and macro/allow exclusions. Build risks track HIR visitor and pattern binding API changes.
