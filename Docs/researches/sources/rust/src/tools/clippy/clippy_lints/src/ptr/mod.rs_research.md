# Research: sources/rust/src/tools/clippy/clippy_lints/src/ptr/mod.rs

## Purpose
Defines the pointer-related Clippy lint module, declares `CMP_NULL`, `MUT_FROM_REF`, `PTR_ARG`, and `PTR_EQ`, and dispatches rustc late-lint callbacks to the specific pointer lint implementations.

## Important APIs/Data Structures
The file declares the `Ptr` lint pass with `declare_lint_pass!`. It imports child modules `cmp_null`, `mut_from_ref`, `ptr_arg`, and `ptr_eq`.

## Control Flow
`check_trait_item` handles required trait methods without bodies, running `mut_from_ref` and `ptr_arg` for function signatures. `check_body` identifies free functions, inherent impl methods, and provided trait items from HIR parents, then runs body-aware `mut_from_ref` and `ptr_arg`. `check_expr` handles `==`/`!=` binary expressions by running `cmp_null` first and `ptr_eq` only if null comparison did not lint.

## Dependencies
Uses rustc HIR item/body/trait structures, `LateLintPass`, and child pointer modules.

## Integration Points
This is the registration and dispatch layer for pointer lints. It is separate from the operator lint multiplexer even though pointer equality comparisons are binary operators.

## Risks
HIR parent matching decides which functions are analyzed; trait impl methods are intentionally filtered to avoid suggesting signature changes in trait implementations. Ordering between `cmp_null` and `ptr_eq` prevents duplicate diagnostics.

## Test/Build Signals
Tests should prove all four child lints are reachable through the pass, trait item handling works for required/provided methods, trait impl methods are filtered where intended, and null comparisons do not also emit pointer-equality suggestions.
