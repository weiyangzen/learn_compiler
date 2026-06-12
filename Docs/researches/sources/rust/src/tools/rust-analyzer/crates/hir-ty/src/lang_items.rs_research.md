# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/lang_items.rs

## Purpose
This small file maps parsed binary operators to the Rust lang items that implement overloaded operator behavior. It gives inference and method lookup a single helper for finding both the trait and method lang item associated with an operator.

## Important APIs/data structures
- `lang_items_for_bin_op` accepts `hir_def::lang_item::LangItems` and `syntax::ast::BinaryOp`.
- The return type is `Option<(Option<FunctionId>, Option<TraitId>)>`, representing the operator method lang item and trait lang item.
- It covers arithmetic, compound assignment, and comparison operators.

## Control flow
The function pattern-matches on `BinaryOp`. Logical operators and plain assignment return `None` because they are not trait-dispatched here. Arithmetic operators map to `Add`, `Mul`, `Sub`, `Div`, `Rem`, shifts, and bitwise traits/methods. Compound assignments map to the corresponding `*Assign` traits/methods. Comparison operators map equality to `PartialEq::{eq,ne}` and ordering comparisons to `PartialOrd::{le,lt,ge,gt}`.

## Dependencies
The code depends on `hir_def::{FunctionId, TraitId, lang_item::LangItems}` and syntax AST operator enums: `BinaryOp`, `ArithOp`, `CmpOp`, and `Ordering`.

## Integration points
Expression inference can call this helper when lowering or checking binary operators, then use the returned trait and function IDs for overload resolution or diagnostics. The helper relies on the crate-level lang-items table already being populated by `hir_def`.

## Risks
Missing lang items are represented as `None` inside the tuple, so callers must handle partially unavailable core/operator definitions. The helper intentionally excludes logical operators and simple assignment; using it blindly for all binary syntax would miss those non-overloaded semantics.

## Test/build signals
There are no tests in this file. Coverage is indirect through binary operator inference, overloaded operator, comparison, and assignment tests elsewhere in `hir-ty`.
