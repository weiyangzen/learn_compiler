# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/cmp/partial_eq.rs

## Purpose
Generates builtin `PartialEq` implementations and the companion marker impl for `StructuralPartialEq`.

## Important APIs/Data Structures
- `expand_deriving_partial_eq` emits `StructuralPartialEq` and `PartialEq` impls.
- `get_substructure_equality_expr` constructs equality chains for structs/enums.
- `get_field_equality_expr`, `peel_refs`, and `wrap_block_expr` prepare individual comparisons.

## Control Flow
First, a `StructuralPartialEq` impl is generated without adding the trait as a bound. Then a `PartialEq` impl with an inline `eq` method is generated. For struct or matching enum variant fields, scalar-looking fields are compared first, then compound fields, joined with `&&`; empty fields return `true`. For enum discriminants, the discriminant comparison is optionally combined with the variant match expression.

## Dependencies
Uses generic derive framework, rustc AST expression helpers, `BinOpKind`, borrow/mutability inspection, `thin_vec`, and local path macros.

## Integration Points
Called by builtin derive dispatch. The structural marker supports pattern matching and const structural equality behavior, while the generic derive engine supplies field/discriminant substructures.

## Risks
The scalar-first heuristic is symbol based and can reorder comparisons in surprising but intended ways. Peeling immutable refs and wrapping blocks affects generated code readability and correctness. `StructuralPartialEq` must skip trait-as-bound to avoid incorrect generic obligations.

## Test/Build Signals
Tests should cover field order effects, enum discriminant comparisons, fieldless cases, block field expressions, reference peeling, structural marker impl generation, and union rejection through the main `PartialEq` impl.
