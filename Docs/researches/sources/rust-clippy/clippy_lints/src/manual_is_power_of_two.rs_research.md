# Research: sources/rust-clippy/clippy_lints/src/manual_is_power_of_two.rs

## Purpose
Implements `MANUAL_IS_POWER_OF_TWO`, detecting `x.count_ones() == 1` and `x & (x - 1) == 0` forms for unsigned integers.

## Important APIs/Data Structures
`ManualIsPowerOfTwo` stores MSRV. Helpers identify count-one receivers, `x - 1` relationships, bit-and patterns, and unexpanded binary operands.

## Control Flow
`check_expr` matches non-expanded equality comparisons. It checks both operand orders for `count_ones() == 1` and bit-mask zero tests. `build_sugg` rejects const contexts before `CONST_IS_POWER_OF_TWO` and emits `receiver.is_power_of_two()`.

## Dependencies
Uses HIR method and type-relative call matching, `ty_from_hir_ty`, `SpanlessEq`, integer literal checks, type checking for unsigned integer receivers, and MSRV gates.

## Integration Points
Standalone late lint over expressions. It integrates with const-context availability and Clippy snippet generation.

## Risks
Only unsigned integer forms are accepted; signed or complex equivalent tests are ignored. `unexpanded_binop_operands` prevents macro-derived suggestions.

## Test/Build Signals
Tests should cover both idioms, reversed operands, type-relative `count_ones`, signed suppression, const-context MSRV, and macro suppression.
