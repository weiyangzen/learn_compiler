# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_rem_euclid.rs

## Purpose
Detects the common remainder-normalization expression `(x % c + c) % c` and suggests `x.rem_euclid(c)`.

## Important APIs/Data Structures
`MANUAL_REM_EUCLID` is implemented by `ManualRemEuclid { msrv }`. Helpers `check_for_unsigned_int_constant` and `check_for_either_unsigned_int_constant` evaluate constants as nonnegative `u128` values using `ConstEvalCtxt` and `FullInt`.

## Control Flow
`check_expr` matches an outer remainder whose left side is an addition. One add operand must be an unsigned constant equal to the outer divisor. The other add operand must be `x % same_const`. The repeated divisor must be nonzero, all spans must share context, MSRV must support `rem_euclid`, and const contexts require const support. The receiver must be a parameter or typed local before the suggestion is emitted.

## Dependencies
Uses HIR binary matching, constant evaluation, source snippets, MSRV configuration, const-context detection, and HIR parent-node inspection for parameter/local type annotation checks.

## Integration Points
The lint integrates as a late expression check and uses Clippy's const evaluator to support constants beyond literals.

## Risks
The lint is deliberately narrow to avoid inference and signedness surprises. It only tracks local identifiers for the inner remainder receiver and rejects inferred local types.

## Test/Build Signals
Tests should include constants on either side of addition, const contexts, zero divisors, inferred locals, parameters, typed locals, mismatched constants, external macros, and MSRV gates.
