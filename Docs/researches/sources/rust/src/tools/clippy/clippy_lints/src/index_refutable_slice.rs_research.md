# Research: sources/rust/src/tools/clippy/clippy_lints/src/index_refutable_slice.rs

## Purpose
This file implements `INDEX_REFUTABLE_SLICE`, suggesting slice patterns in `if let` bindings when the bound slice is only used for immutable indexed access.

## Important APIs/Data Structures
`IndexRefutableSlice` stores `max_suggested_slice` and `Msrv`. `SliceLintInformation` records the binding identifier, whether replacement bindings need `ref`, binding pattern spans, and indexed-use spans. Helpers include `find_slice_values`, `filter_lintable_slices`, `lint_slice`, and `SliceIndexLintingVisitor`.

## Control Flow
`check_expr` recognizes non-expanded `if let`, ensures the lint is allowed and slice patterns are supported by MSRV, finds immutable slice-like bindings in the pattern, then walks the then-scope to ensure each candidate is used only through read-only address-of indexed access with constant indices below the configured maximum. For each remaining candidate, it suggests replacing bindings with `[name_0, ..]`-style slice patterns and replacing indexed expressions with generated binding names.

## Dependencies
The module depends on Clippy higher-level `IfLet`, constant evaluation, type checking for slice/index element types, copy detection, HIR visitors with nested-body filtering, MSRV utilities, and indexed maps/sets for stable suggestion order.

## Integration Points
This standalone late lint reads `Conf::max_suggested_slice_pattern_length` and `Conf::msrv`. It respects local lint allowances before doing deeper analysis.

## Risks
The lint is intentionally narrow: immutable access only, `if let` only, constant indices only, and read-only address-of parent shape. Suggestions are `MaybeIncorrect` because changing binding patterns can affect ownership, reference levels, and match refutability.

## Test/Build Signals
Tests should cover copy and non-copy element types, multiple pattern spans, non-index uses, mutable/ref-mut bindings, subpatterns, indices above the maximum, MSRV before slice patterns, macro expansions, and read/write indexed access.
