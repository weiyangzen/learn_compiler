# Research: sources/rust-clippy/clippy_lints/src/manual_rem_euclid.rs

## Purpose
Implements `MANUAL_REM_EUCLID`, detecting `((x % c) + c) % c` and suggesting `x.rem_euclid(c)`.

## Important APIs/Data Structures
`ManualRemEuclid` stores MSRV. Helpers `check_for_either_unsigned_int_constant` and `check_for_unsigned_int_constant` const-evaluate modulus constants as unsigned values.

## Control Flow
`check_expr` matches a remainder of an addition where one addend is another remainder. It requires all relevant spans to share context, avoids external macros, confirms all three constants are equal and nonzero, and requires the dividend to be a parameter or a local with explicit type. It also gates const contexts on `REM_EUCLID_CONST`. The suggestion is `x.rem_euclid(c)`.

## Dependencies
Uses HIR binary matching, `ConstEvalCtxt::eval_full_int`, local resolution, parent HIR node inspection, MSRV constants, and context-aware snippets.

## Integration Points
Standalone late lint over expressions. It integrates with const-context availability and type annotation checks to avoid inference changes.

## Risks
The pattern is narrow and requires literal/evaluable constants. Explicit-type restriction prevents inference regressions but misses some safe rewrites.

## Test/Build Signals
Tests should cover operand order in addition, signed/unsigned constants, zero divisor suppression, type annotation requirements, const contexts, MSRV, and macro suppression.
