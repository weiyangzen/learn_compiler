# Research: sources/rust-clippy/clippy_lints/src/useless_vec.rs

## Purpose

`useless_vec.rs` implements the `USELESS_VEC` performance lint. It finds `vec!` invocations that can be replaced with arrays or slices without requiring heap allocation.

## Important APIs and Data Structures

- `UselessVec` stores stack-size threshold, MSRV, test allowance, and `span_to_state`.
- `VecState` buffers whether a macro callsite can be changed or must remain a `Vec`.
- `VecToArray` represents usage analysis outcomes.
- `SuggestedType` describes whether to suggest an array, shared slice, or mutable slice.
- `expr_usage_requires_vec()`, `size_of()`, `adjusts_to_slice()`, and `suggest_type()` drive the decision logic.

## Control Flow

`check_expr()` recognizes `vec!` or borrowed `vec!` syntax through `higher::VecArgs`, skips test code when configured, and asks whether surrounding usage requires `Vec`. Possible replacements are size-checked against `too_large_for_stack`; repeat forms also require `Copy` element type and constant length. Candidate states are stored by macro callsite span so later expanded uses can cancel a prior suggestion. `check_crate_post()` emits remaining `Change` states with array or slice replacements.

## Dependencies

The lint depends on Clippy configuration, HIR high-level `vec!` parsing, const evaluation, layout computation, local-use visitors, slice adjustment checks, MSRV for array `IntoIterator`, comment detection, and test detection.

## Integration Points

It integrates with late expression analysis and defers diagnostics until crate end to handle repeated macro argument expansions correctly. It uses Clippy's `VEC_METHODS_SHADOWING_SLICE_METHODS` to decide whether local uses still work on slices.

## Risks

Changing `Vec` to an array or slice can alter ownership, mutability, stack use, and method availability. The buffered state prevents known macro false positives but requires correct callsite span identity. Stack-size and `Copy` checks are conservative and can leave false negatives.

## Test and Build Signals

Tests should cover borrowed vecs, let-bound vecs used only as slices, indexing, slice-compatible methods, real Vec-only uses, repeat syntax, non-`Copy` repeats, stack threshold limits, for loops gated by MSRV, tests under config, comments in macro calls, and duplicated macro arguments. Build signals include layout and high-level vec parser compatibility.
