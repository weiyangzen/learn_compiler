# Research: sources/newlib-cygwin/newlib/libc/machine/h8500/mulsi3.c

## Purpose
Implements H8/500 32-bit and partial-size multiplication helpers, plus another `__mulhi3` definition.

## Important APIs/Data Structures
Exports `__mulsi3`, `__mulpsi3`, and `__mulhi3`. Uses a union splitting `long` into high/low unsigned words for partial products.

## Control Flow
`__mulsi3` fast-paths when both high words are zero, otherwise normalizes signs, computes low*low and cross partial products, combines them, and reapplies sign. `__mulpsi3` delegates to C multiplication. The local `__mulhi3` uses shift/add multiplication.

## Dependencies
Depends on long layout, word size, and compiler helper naming for H8/500.

## Integration Points
Used by compiler-generated multiply operations where hardware support is insufficient.

## Risks
Risks include duplicate `__mulhi3` with `mulhi3.c`, signed overflow/negation edge cases, and union layout assumptions. Cross-product truncation must match 32-bit modulo multiplication semantics.

## Test/Build Signals
Build/link should confirm helper symbol uniqueness. Arithmetic tests should cover signed/unsigned-like operands, high-word nonzero values, and negative edge cases.
