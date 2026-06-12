# Research: sources/newlib-cygwin/winsup/cygwin/math/cephes_emath.c

## Purpose
Implements Cephes extended-precision arithmetic over 16-bit-word encoded floating values for conversion, addition/subtraction, multiplication/division, comparison, normalization, rounding, and floor operations.

## Important APIs/Data Structures
Exports helpers including `__emovi`, `__eaddm`, `__esubm`, `__edivm`, `__emulm`, `__emdnorm`, `__emul`, `__toe64`, `__ecmp`, `__eshift`, `__enormlz`, `__emovo`, `__eiremain`, `__eadd1`, `__efloor`, `__esub`, `__ediv`, and `__e64toe`.

## Control Flow
Low-level mantissa add/subtract and multiply/divide routines feed normalization and rounding. Higher-level entry points classify signs/special values, align operands, perform integer-word arithmetic, normalize exponents, and convert between internal and external layouts.

## Dependencies
Includes only `cephes_emath.h`, which supplies representation constants, inline classification/move/shift helpers, and special-value constructors.

## Integration Points
This is the implementation half of the extended arithmetic subsystem used where long-double conversion or high-precision intermediate math is needed.

## Risks
Carry propagation, sticky-bit rounding, sign handling, and subnormal normalization are fragile. The code has many label-driven paths, so small control-flow edits can break rare edge cases.

## Test/Build Signals
Unit tests should compare against known high-precision references for add, subtract, multiply, divide, floor, compare, shifts, conversion to/from 64-bit layout, NaN, infinity, zero, subnormal, and overflow cases.
