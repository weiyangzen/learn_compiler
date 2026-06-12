# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/divsi3.s

## Purpose
Implements signed 32-bit integer division for Hexagon as `__hexagon_divsi3`, with `__qdsp_divsi3` alias.

## Important APIs/Data Structures
Arguments are scalar registers `r0` and `r1`, with quotient returned in `r0`. Predicates hold operand sign and comparison state; `r3:2` is used for shifted quotient-bit management.

## Control Flow
The routine computes absolute values, detects sign of the final quotient, handles divisor-greater-than-dividend and one-step cases, then executes a loop shifting the divisor/quotient bit down while subtracting when possible. The final quotient is conditionally negated.

## Dependencies
Uses Hexagon scalar arithmetic, `cl0`, vector shift helpers on `r3:2`, `loop0`, and `FUNCTION_BEGIN`/`FUNCTION_END`.

## Integration Points
Resolves compiler-emitted signed 32-bit division calls on Hexagon and maps QDSP naming to the same body.

## Risks
Signed division edge cases rely on wrapping behavior around minimum values. The early-return predicates are compact and sensitive to compare direction. Division-by-zero behavior is not mediated by a Rust panic path.

## Test/Build Signals
Build should export both names. Tests should cover positive/negative combinations, divisor greater than dividend, quotient one, exact and inexact divisions, `i32::MIN`, `-1`, `1`, and zero-divisor target behavior if specified by the test harness.
