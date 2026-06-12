# Research: sources/rust-clippy/clippy_lints/src/neg_cmp_op_on_partial_ord.rs

## Purpose
Warns about negated `<`, `<=`, `>`, or `>=` comparisons on types that implement `PartialOrd` but not `Ord`, where incomparability can make negation misleading.

## Important APIs/Data Structures
Defines `NEG_CMP_OP_ON_PARTIAL_ORD` and pass `NoNegCompOpForPartialOrd`. The core check matches `ExprKind::Unary(UnOp::Not, inner_binary)`.

## Control Flow
`check_expr` looks for `!(lhs < rhs)`-style forms outside external macros. It reads the left operand type, checks implementation of diagnostic item `Ord` and lang item `PartialOrd`, then emits when `PartialOrd` is implemented but `Ord` is not.

## Dependencies
Uses HIR binary/unary operators, Clippy `implements_trait`, rustc diagnostic/lang item lookup, and lint context macro-span filtering.

## Integration Points
Complements comparison-readability lints by focusing on type semantics rather than syntactic simplification.

## Risks
The check assumes the left operand type represents the comparison semantics. It gives no rewrite because a correct `partial_cmp` expression depends on the intended logic.

## Test/Build Signals
UI tests should cover floats, custom `PartialOrd` without `Ord`, fully ordered integers, macro expansions, all four relational operators, and non-negated comparisons.
