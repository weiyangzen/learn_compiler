# Research: sources/rust-clippy/clippy_lints/src/transmute/transmute_undefined_repr.rs

## Purpose
Implements the `TRANSMUTE_UNDEFINED_REPR` transmute sub-lint, detecting transmutes where one or both sides have Rust layouts that are not stable enough to justify bit reinterpretation.

## Important APIs/Data Structures
`check` is the exported helper for the parent transmute lint. Internal state is represented by `ReducedTys` and `ReducedTy`, with helper routines `reduce_refs`, `reduce_ty`, `is_zero_sized_ty`, `is_size_pair`, and `same_except_params`.

## Control Flow
`check` erases regions, repeatedly strips matching references/pointers, reduces wrapper structs/tuples/arrays, and decides whether the remaining shape is ordered, unordered, type-erasing, or ordinary. It emits diagnostics when unordered layouts cross layout boundaries or when fat pointers are treated as concrete layouts.

## Dependencies
Uses rustc type APIs for normalization, layout, ADT repr inspection, and sizing; uses `clippy_utils::diagnostics::span_lint_and_then` and `clippy_utils::ty::is_c_void`.

## Integration Points
Called by the transmute lint dispatcher after source and target types are known; returns `true` when it handled the transmute so sibling checks can stop.

## Risks
False positives/negatives depend on conservative layout modeling. The code intentionally permits type-erasure cases and same generic ADTs with only parameter differences, and has a TODO for union field validation and const generic comparisons.

## Test/Build Signals
Exercise with Clippy UI tests involving `repr(Rust)` structs, `repr(C)` wrappers, fat pointers, ZST fields, arrays, tuples, unions, `c_void`, and generic instantiations. Build signal is successful compilation against current rustc layout/type APIs.
