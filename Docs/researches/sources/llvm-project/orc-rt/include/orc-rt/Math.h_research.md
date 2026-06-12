# Research: sources/llvm-project/orc-rt/include/orc-rt/Math.h

## Purpose
Provides small constexpr math helpers for ORC-RT.

## Important APIs/Data Structures
Defines `isPowerOf2<T>` and `nextPowerOf2<T>`.

## Control Flow
`isPowerOf2` checks nonzero and single-bit state. `nextPowerOf2` propagates the highest set bit rightward by repeated shifts, then adds one.

## Dependencies
Depends on `<cstdint>` and `<limits>`.

## Integration Points
Used by `BitmaskEnum.h` to compute enum masks and bit widths.

## Risks
`nextPowerOf2(0)` returns `1`, and values above the highest representable power of two can overflow. Signed types may have surprising behavior if negative values are passed.

## Test/Build Signals
Constexpr tests for zero, powers of two, non-powers, and boundary values would cover the helper.
