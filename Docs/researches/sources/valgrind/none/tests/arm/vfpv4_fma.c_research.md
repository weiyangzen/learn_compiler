# Research: sources/valgrind/none/tests/arm/vfpv4_fma.c

## Purpose

`vfpv4_fma.c` is a Valgrind ARM test focused on VFPv4 fused multiply-add/subtract instruction families. It checks scalar single- and double-precision forms of `vfma`, `vfms`, `vfnma`, and `vfnms` across ordinary finite values plus NaN and infinity edge cases. The output is raw register words, making it suitable for bit-level expected-output comparison.

## Important APIs and Data Structures

- `f2u(float)`, `f2u0(double)`, and `f2u1(double)` convert floating-point values to their raw 32-bit word representations.
- `TESTINSN_bin_f64` initializes a destination D register from a `0x3f800000` memory block, loads D-register operands from two 32-bit words each, executes a passed FMA instruction, stores the destination, and prints destination/source words.
- `TESTINSN_bin_f32` performs the same pattern for S-register operands and destinations.
- The test values include `NAN`, `INFINITY`, `-INFINITY`, zero, and varied positive/negative finite operands.

## Control Flow

`main()` prints four section headers: `VFMA`, `VFMS`, `VFNMA`, and `VFNMS`. Under each section it invokes `TESTINSN_bin_f64` for many D-register combinations and then `TESTINSN_bin_f32` for matching S-register scenarios. Register choices intentionally span low and high S/D registers and include repeated destination/source patterns.

Each macro-generated case is self-contained. It initializes destination state, loads sources, executes exactly one FMA-family instruction, stores the destination, and prints the instruction mnemonic with raw destination and operand words. There is no input-dependent branching or external state beyond the deterministic sequence of macro calls.

## Dependencies

The source includes `<stdio.h>`, `<string.h>`, and `<math.h>`. It requires GCC-style ARM inline assembly and VFPv4 assembler support for fused multiply-add/subtract mnemonics in both F32 and F64 forms. Linking may need the math library depending on the build environment for `NAN`/`INFINITY` constants and related math support.

## Integration Points

This file integrates as a Valgrind expected-output test for VFPv4 FMA semantics. It stresses decoder support, high-register encoding, destination accumulation behavior, sign variants, and special floating-point values. The raw-word output avoids locale-dependent float formatting and lets the harness compare exact bit patterns.

## Risks

Fused operations are sensitive to target semantics: a non-fused implementation, different NaN canonicalization, or different exception/rounding behavior can produce different bits. The destination register is preloaded and participates in FMA semantics, so any change to the sentinel initialization changes expected results. The macro names use `Qd` in some print text even for scalar registers, so report consumers should treat the printed fields as raw destination words rather than a precise architectural register class label.

## Test/Build Signals

The file should compile only with a target/toolchain that supports VFPv4 FMA instructions. A successful run exits `0` after printing all four sections. In the Valgrind suite, the meaningful signal is exact stdout match for every raw result word, especially NaN/infinity cases where fused semantics are easiest to regress.
