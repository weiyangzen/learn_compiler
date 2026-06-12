# Research: sources/valgrind/none/tests/amd64/fxtract.c

## Purpose

This file is a focused x87 regression test for the `fxtract` instruction. It checks how Valgrind handles extraction of significand and exponent from a broad set of double-precision inputs, including normal positive and negative values, signed zero, infinities, NaNs, near-minimum normals, and subnormals.

## Important APIs/Data Structures

- Global `double arg`, `res1`, and `res2` are shared between C and the out-of-line assembly routine.
- `do_fxtract()` is declared in C and defined by a file-scope `asm` block.
- The assembly routine performs `finit`, loads `arg` with `fldl`, executes `fxtract`, stores two x87 stack results with `fstpl res1` and `fstpl res2`, and returns.
- `try(double x)` scales the input by a constant close to `sqrt(2)`, clears result globals, calls `do_fxtract()`, and prints the original argument and two extracted results.
- `main()` enumerates positive and negative input ranges and edge cases.

## Control Flow

`main()` first feeds 40 positive values derived from `1.27 + (i * 10 - 200)`, then tests positive zero, positive infinity, NaN, a descending set around `e-308`, and very small subnormal-scale constants down to `1.3e-324`. It prints a blank line, then repeats the same coverage with negative inputs, negative zero, negative infinity, and negative NaN.

For each value, `try()` multiplies by `1.414213562373049`, resets `res1` and `res2`, and calls `do_fxtract()`. The assembly routine resets the x87 state, performs extraction, and pops the two results into globals. The print format emits the original argument in scientific notation and the extracted values as fixed-width decimal floats.

## Dependencies

The source uses `stdio.h` and `math.h`, GCC-compatible top-level assembly, x87 instructions, and C library floating operations for infinity and NaN creation. It does not include Valgrind-specific headers. The assembly is AT&T syntax and assumes amd64 System V style symbol linkage and an x87 FPU model.

## Integration Points

The integration point is deterministic stdout from a native amd64 test executable. Valgrind's amd64 frontend and x87 execution model must translate `finit`, `fldl`, `fxtract`, and `fstpl` in a way that produces the expected significand/exponent transcript. The test is especially useful for validating subnormal normalization, sign handling, and special x87 stack behavior because `fxtract` leaves two values on the x87 stack.

## Risks

The test prints decimal values rather than raw bits, so differences in host formatting or floating environment could cause expected-output drift. Extremely small literals such as `1.3e-324` may round to zero at compile time depending on compiler behavior, though that is part of the edge surface being exercised. Resetting the FPU with `finit` inside the assembly routine makes the test deterministic but also masks any caller-provided x87 control-word state.

## Test/Build Signals

Build success requires an assembler that accepts x87 mnemonics in a file-scope `asm` block and linking of `sqrt` support from `math.h` usage. Runtime success is measured by stdout comparison: each input line has the form `<arg> -> <res1> <res2>`, with a blank line separating positive and negative sections. There is no internal failure counter or explicit success line.
