# Research: sources/newlib-cygwin/newlib/libc/machine/h8500/divhi3.S

## Purpose
Implements signed 16-bit divide/mod helper `__divmodhi4` for H8/500.

## Important APIs/Data Structures
Exports `__divmodhi4`; inputs are in `r1` and `r4`, result/reminder are in `r0/r1` per comments. The `RET` macro selects `prts` or `rts` depending on `__CODE__`.

## Control Flow
The routine normalizes signs of numerator and denominator, uses unsigned `divxu.w`, then negates quotient and/or remainder to match signed division semantics.

## Dependencies
Depends on H8/500 divide instruction `divxu.w`, condition codes, and code-model macro `__CODE__`.

## Integration Points
Used as a compiler runtime helper for 16-bit division and modulus operations.

## Risks
Risks include divide-by-zero behavior delegated to hardware, sign correction for negative remainders, and ABI expectations for which register holds quotient/reminder.

## Test/Build Signals
Assemble for both code models if applicable; test signed division/modulus across positive, negative, zero numerator, and edge values.
