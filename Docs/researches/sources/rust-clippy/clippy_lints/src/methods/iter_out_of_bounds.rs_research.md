# Research: sources/rust-clippy/clippy_lints/src/methods/iter_out_of_bounds.rs

## Purpose
`iter_out_of_bounds.rs` detects `skip` or `take` counts larger than a known finite iterator length. The file is part of Clippy's `methods` lint area and reports through `ITER_OUT_OF_BOUNDS`.

## Important APIs/Data Structures
Entry points: `check`, `check_skip`, `check_take`. Notable helpers: `expr_as_u128`, `get_iterator_length`. Diagnostics are emitted with `span_lint_and_note`.

## Control Flow
The control path starts from `check`, `check_skip`, `check_take`, then layers guards for method-call pattern matching, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: matches chained method-call shapes before applying a lint.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_ast`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `super`. The file relies on diagnostic symbols such as `ArrayIntoIter`, `IterEmpty`, `IterOnce`, `Iterator`, `SliceIter`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `iter_out_of_bounds`. It reports through `ITER_OUT_OF_BOUNDS`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. Type integration is centered on `Iterator`, preventing lookalike user methods from triggering most rewrites.

## Risks
The main risk is false positives from matching only method names; this file mitigates that with type, trait, or diagnostic-item checks before emitting.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Build signals are successful resolution of `clippy_utils`, `rustc_ast`, `rustc_hir`, `rustc_lint`, `rustc_middle`, `super` and continued availability of the diagnostic symbols `ArrayIntoIter`, `IterEmpty`, `IterOnce`, `Iterator`, `SliceIter`.
