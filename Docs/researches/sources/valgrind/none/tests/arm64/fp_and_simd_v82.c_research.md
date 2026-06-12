# Research: sources/valgrind/none/tests/arm64/fp_and_simd_v82.c

## Purpose
`fp_and_simd_v82.c` is an AArch64 Valgrind none-test that exercises ARMv8.2 half-precision floating-point and SIMD instruction decoding/execution. It builds a large matrix of generated tests for scalar `h` registers and vector `.4h`/`.8h` forms, then runs them in a fixed order from `main()`.

## Important APIs/Data Structures
- `GEN_THREEVEC_TEST(...)` generates test functions for instructions with destination, first source, and second source vector/scalar register operands.
- `GEN_TWOVEC_TEST(...)` generates test functions for instructions with destination and one source operand, including zero-comparison forms.
- Generated functions use names such as `test_fadd_h_00_01_02`, `test_fabs_8h_00_01`, and `test_fcmgtz_4h_00_01`, matching the instruction mnemonic, lane shape, and register numbers.
- `V128` is asserted to be 16 bytes before any tests run, so the harness assumes 128-bit SIMD register storage.
- `TyH` is passed to every generated test, identifying half-precision element type for the shared SIMD test machinery.

## Control Flow
The file first declares generated test cases in the same order used by `main()`. `main()` validates `sizeof(V128) == 16`, prints a heading for each instruction form, and calls every generated `test_*` function behind an always-true `if (1)` guard. The execution order covers arithmetic (`FADD`, `FADDP`, `FABS`, `FNEG`, `FSQRT`, `FABD`), absolute comparisons (`FACGT`, `FACGE`), conditional compare (`FCCMP`, `FCCMPE`), and comparison families (`FCMEQ`, `FCMGE`, `FCMGT`, `FCMLE`, `FCMLT`) across scalar, vector, and zero-immediate variants. The trailing comment repeats the tested instruction list as a searchable index.

## Dependencies
- Standard headers: `<stdio.h>` for progress headings and `<assert.h>` for the `V128` size check.
- Local `"simd.h"` supplies the generated-test macros, `V128`, `TyH`, and the underlying register/input/output comparison harness. This report is scoped to the listed source file, so the exact macro expansion is treated as an external helper contract.
- The compiler/assembler must accept AArch64 ARMv8.2 half-precision SIMD mnemonics such as `fadd h0, h1, h2` and `fcmle v0.8h, v1.8h, #0.0`.

## Integration Points
- Integrates with Valgrind's `none/tests/arm64` regression suite as an architecture-specific executable test.
- The generated inline-assembly snippets provide direct coverage for Valgrind's ARM64 instruction decoder and simulator rather than testing C floating-point operators.
- Output headings group failures by instruction class when the test is run directly or under the Valgrind test driver.
- Register-number permutations intentionally exercise many destination/source register encodings, including high SIMD registers up to `v31`.

## Risks
- The file depends heavily on `simd.h` macro behavior; a harness change can alter all generated tests while leaving this source unchanged.
- The exhaustive macro call pattern is repetitive, so omissions or copy/paste register mistakes are hard to spot manually.
- Tests are half-precision specific and require ARMv8.2 FP16 assembler/runtime support; building on an unsupported target will fail before runtime.
- `assert()` can be disabled by `NDEBUG`, weakening the only explicit local invariant check in this file.

## Test/Build Signals
- Build success confirms the toolchain accepts the tested ARM64 FP/SIMD instruction spellings and the local SIMD test macros expand correctly.
- Runtime success is process exit `0` after all generated `test_*` functions execute.
- Runtime output prints each instruction family heading, which helps identify the active block before an assertion or harness failure.
- No standalone expected-output data appears in this file; pass/fail behavior is delegated to the generated tests from `simd.h`.
