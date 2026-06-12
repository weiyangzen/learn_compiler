# Research: sources/valgrind/none/tests/amd64/avx_estimate_insn.c

## Purpose

`avx_estimate_insn.c` tests AVX reciprocal and square-root estimate instructions. It focuses on scalar and packed, 128-bit and 256-bit forms where approximate results are expected but still must be decoded, lifted, and printed consistently by the test harness.

## Important APIs and Data Structures

- Includes `avx_tests.h` for aligned `Block` storage, deterministic random initialization, generated test functions, and `DO_D()`.
- Defines tests for `vrcpss`, `vrcpps`, `vsqrtss`, `vsqrtps`, `vsqrtpd`, `vrsqrtss`, and `vrsqrtps`.
- Covers both scalar three-operand forms and packed forms, including 256-bit `ymm` variants for `VRCPPS`, `VSQRTPS`, `VSQRTPD`, and `VRSQRTPS`.

## Control Flow

Each `GEN_test_RandM` invocation creates a register/memory pair test. `main()` runs all eleven generated tests with `DO_D()`, so each runs three deterministic iterations. The generated harness prints before/after vector block state for register and memory operand forms.

## Dependencies

The file depends on `avx_tests.h` and its indirect standard-library and `memalign32()` dependencies. It requires assembler and runtime support for the listed AVX floating-point estimate and square-root instructions.

## Integration Points

This is a focused companion to the broader AVX tests. It uses the same output protocol and register conventions as `avx-1.c`, which lets reciprocal/square-root estimate behavior be tracked separately while still feeding the same Valgrind AMD64 regression mechanism.

## Risks

- Estimate instructions can have implementation-defined approximation details, especially reciprocal and reciprocal-square-root operations. Output stability depends on the tested execution environment matching the expected approximation behavior.
- Floating-point inputs generated as raw bytes can encode NaNs, infinities, and denormals; those cases can expose differences in exception and result handling.
- Scalar forms combine old destination lanes with computed scalar lanes, so upper-lane preservation must be modeled accurately.

## Test and Build Signals

Healthy signals are successful compilation and stable before/after stdout for all eleven tests. Failures can appear as unsupported instruction assembly/runtime traps or numeric-output drift in approximate packed/scalar results.
