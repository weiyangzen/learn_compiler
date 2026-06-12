# Research: sources/valgrind/none/tests/x86/fxtract.c

## Purpose
This file tests x87 `fxtract`, which splits a floating-point value into significand and exponent. It covers normal values, signed zero, infinities, NaNs, subnormals, and extremely small magnitudes for both signs.

## Important APIs/Data Structures
Globals `arg`, `res1`, and `res2` are the assembly input and output slots. `do_fxtract` is a top-level assembly function that loads `arg`, executes `fxtract`, and stores the two x87 stack results. `print_double` normalizes formatted output for finite values, infinities, and NaNs. `try(double x)` prepares one test case.

## Control Flow
`main` calls `try` over positive finite ranges, special positive values, positive subnormal ranges, then repeats for negative values after a blank line. `try` scales the input by an approximate square root of two, clears outputs, calls `do_fxtract`, prints `arg`, `res1`, and `res2`, and returns.

## Dependencies
The file depends on `tests/asm.h`, `<stdio.h>`, `<math.h>`, and `<stdbool.h>`. It uses x87 assembly instructions `finit`, `fldl`, `fxtract`, and `fstpl`, plus compiler builtins for infinity and NaN.

## Integration Points
This test exercises Valgrind's x87 stack semantics, special floating-point value handling, and formatting-stable result capture. It is useful for translator changes involving x87 decomposition or subnormal normalization.

## Risks
NaN sign printing and exact subnormal behavior can vary across platforms and libraries. The assembly function uses global symbol references and 32-bit-style Valgrind symbol decoration. The source defines a function named `try`, which is valid C but can be awkward if ever compiled as C++.

## Test/Build Signals
Successful execution prints a deterministic table of input, significand, and exponent results. Output mismatches indicate `fxtract` semantic differences, x87 stack-order mistakes, or formatting/sign handling changes for special values.
