# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/bit_mask.rs

## Purpose

Implements the BAD_BIT_MASK and INEFFECTIVE_BIT_MASK analysis for comparisons whose operand is a constant bit mask expression. It proves cases such as `(x & mask) == value` being impossible or `(x | mask) < power_of_two` being equivalent to comparing `x` directly.

## Important APIs/Data Structures

`check` is called for every binary expression by the operators pass. Helpers include `invert_cmp`, `check_compare`, `check_bit_mask`, `check_ineffective_lt`, `check_ineffective_gt`, and `fetch_int_literal`. The code works over `BinOpKind`, HIR `Expr`, `Span`, and `clippy_utils::consts::Constant`.

## Control Flow

`check` first keeps only comparison operators, then finds a constant comparison operand and normalizes literal-on-left comparisons by inverting the operator. `check_compare` requires the compared expression to be a bitwise binary expression and strips comparison high bits to the primitive integer width. `check_bit_mask` applies operator-specific formulas and emits BAD_BIT_MASK or INEFFECTIVE_BIT_MASK.

## Dependencies

Uses Clippy constant evaluation, `span_lint`, `is_from_proc_macro`, rustc HIR binary operators, primitive type sizing, and lint declarations from `operators/mod.rs`.

## Integration Points

Integrated from `Operators::check_expr` after every binary expression is matched. It shares the operator module's constant-evaluation and diagnostic infrastructure but owns the bit-mask arithmetic rules.

## Risks

False positives are possible if constant evaluation or type-width clipping diverges from Rust integer semantics. The lint deliberately skips proc-macro-generated bit operations and only knows a limited set of ineffective-mask formulas.

## Test/Build Signals

Signals are Clippy UI tests for `bad_bit_mask` and `ineffective_bit_mask`, especially signed/unsigned widths, literal-on-left comparisons, proc-macro spans, and power-of-two thresholds. Build failures usually indicate changes in HIR `BinOpKind` or constant APIs.
