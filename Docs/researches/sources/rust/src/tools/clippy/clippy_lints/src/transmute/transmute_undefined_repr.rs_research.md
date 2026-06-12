# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/transmute_undefined_repr.rs

## Purpose
Detects `mem::transmute` uses where one or both sides have an undefined or unstable Rust layout, especially unordered struct fields, fat pointers, and generic instantiations whose concrete layout may differ.

## Important APIs/Data Structures
The main API is `check(cx, e, from_ty_orig, to_ty_orig) -> bool`. `ReducedTys` tracks reference stripping plus raw/fat-pointer state, while `ReducedTy` classifies normalized types as type-erasure candidates, ordered fields, unordered fields, or other.

## Control Flow
`check` erases regions, repeatedly calls `reduce_refs` and `reduce_ty`, and either refines the compared inner types, emits `TRANSMUTE_UNDEFINED_REPR`, suppresses known-safe erasure cases, or exits with `false`. Helper paths detect zero-sized fields, size-pair tuples, and generic arguments that differ only by parameters.

## Dependencies
Uses rustc type normalization/layout APIs, `clippy_utils::ty::is_c_void`, and `span_lint_and_then`. It depends on the parent `transmute` module for the lint declaration.

## Integration Points
Called by the transmute lint dispatcher after source and destination types are known. It returns `true` when it consumed the lint opportunity so later transmute checks can stop.

## Risks
The classification deliberately errs on not linting when layout cannot be computed. The `same_except_params` helper ignores const parameters, so generic array-like layouts are a known precision gap.

## Test/Build Signals
Relevant tests should cover repr(C) first-field reductions, unordered structs, ZST fields, raw versus reference paths, fat pointer conversions, c_void/empty enum erasure, and generic same-ADT cases.
