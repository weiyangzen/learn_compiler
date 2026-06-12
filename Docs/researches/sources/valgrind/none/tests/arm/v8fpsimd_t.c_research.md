# Research: sources/valgrind/none/tests/arm/v8fpsimd_t.c

## Purpose

`v8fpsimd_t.c` is the Thumb-mode companion to the ARMv8 FP/SIMD test in Valgrind's 32-bit ARM suite. It exercises the same ARMv8 floating-point and SIMD semantics as `v8fpsimd_a.c`, but under Thumb instruction encoding. The generated stdout records vector-register contents and FPSCR state so Valgrind's Thumb decoder and translator can be checked against expected behavior.

## Important APIs and Data Structures

- `LaneTy` communicates the intended lane type to random-vector generation.
- `V128` is the central 128-bit register image used for Q-register setup and capture.
- `randUChar()` is a fixed-seed byte generator; `randV128()` fills vectors and occasionally duplicates F32/F64 or S/D lanes to produce equality-sensitive cases.
- `showV128()` emits the stored vectors as fixed hex strings.
- `IT_EQ`, `IT_NE`, and `IT_AL` are encoding helpers. In Thumb builds, `IT_EQ` and `IT_NE` expand to `it eq ; ` and `it ne ; ` so conditionally executed VFP instructions are valid Thumb assembly.
- `GEN_TWOVEC_QDS_TEST` and `GEN_THREEVEC_QDS_TEST` generate noinline test functions around one instruction string, loading/storing the containing Q registers for S/D/Q operands.

## Control Flow

Execution is a fixed `main()` sequence repeated with `DO50`. The enabled tests cover scalar `vselge`, `vselgt`, `vseleq`, `vselvs`, `vmaxnm`, `vminnm`, directed conversions (`vcvtn`, `vcvta`, `vcvtp`, `vcvtm`) to signed and unsigned 32-bit integers, conditional and unconditional `vrint*` variants, and vectorized F32 forms over D and Q registers. FP16 conversion wrappers are present but skipped with `if (0)`.

Every generated function clears FPSCR and APSR, initializes deterministic vector inputs, loads the target Q containers, emits any Thumb IT prefix required for the instruction, executes the instruction, stores the relevant Q containers, captures FPSCR, and prints a normalized instruction string that omits the IT prefix. Omitting the prefix from stdout keeps ARM and Thumb expected traces focused on semantic differences rather than assembly syntax.

## Dependencies

The file uses standard C headers for printing, assertions, memory initialization, and `isnormal`; it also includes `tests/malloc.h`. It requires GCC-style extended inline assembly in Thumb mode and a toolchain that supports ARMv8-A FP/SIMD instructions with NEON/VFP registers. The documented build line is equivalent to `-march=armv8-a -mfpu=crypto-neon-fp-armv8 -I../../.. -Wall -g` for the Thumb variant.

## Integration Points

This program integrates as a Valgrind expected-output test executable. The Thumb-specific value is exercising instruction decode and conditional execution handling for Thumb IT blocks while preserving the same data setup and print oracle as the ARM build. It complements the ARM-mode file and helps identify encoding-specific regressions.

## Risks

The containing-Q-register arguments are manually maintained for S and D operands and can silently invalidate a case if wrong. Thumb conditional execution requires correct IT prefixes; missing or misplaced prefixes would make assembly fail or alter coverage. Output is sensitive to deterministic random call order. FP result differences from NaN canonicalization, rounding, or FPSCR behavior can produce expected-output churn.

## Test/Build Signals

The source comment documents a Thumb build alongside the ARM build:

```sh
gcc -o v8fpsimd_t v8fpsimd_a.c -march=armv8-a -mfpu=crypto-neon-fp-armv8 -I../../.. -Wall -g
```

In the harness, successful compilation in Thumb mode, clean exit, and exact stdout match are the relevant signals. The output should use the instruction mnemonic without the Thumb IT prefix and should include masked FPSCR values.
