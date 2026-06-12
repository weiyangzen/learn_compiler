# Research: sources/valgrind/none/tests/arm64/simd_v81.c

## Purpose
Tests AArch64 v8.1 vector arithmetic, saturating, and reduction-style instructions using generated inline-assembly wrappers and deterministic vectors.

## Important APIs/Data Structures
Important local APIs/data structures include functions `setV128`, `setV128_idx`, `randUChar`, `randV128`, `showV128`, `main`. Includes are `stdio.h`, `assert.h`, `string.h`, `math.h`. Macros include `False`, `True`, `ITERS`, `GEN_THREEVEC_TEST_RND`, `GEN_THREEVEC_TEST`, `GEN_THREEVEC_TEST_CALLS`, `GEN_THREEVEC_TEST_CALLSI`, `ALL5s_32`, `ALLas_32`, `ALLfs_32`, `UP_32`, `DOWN_32`, and 9 more. The code directly exercises library/syscall APIs such as `printf`. Inline assembly is a central API boundary, binding C operands to architecture instructions under test. Vector data is represented as deterministic `V128` byte-lane unions or through the shared SIMD harness.

## Control Flow
Control flow starts from the file entry point, sets up deterministic inputs, invokes the narrow operation under test, then prints or exits with a status that the Valgrind regression harness can compare.

## Dependencies
Dependencies are the platform C/C++ runtime, headers `stdio.h`, `assert.h`, `string.h`, `math.h`, and Valgrind none-test `.vgtest` metadata outside this source file. It also depends on AArch64 compiler and hardware/translator support for the instruction class under test.

## Integration Points
Integration point is the Valgrind none regression suite: Automake builds the program, `.vgtest` files run it under the none tool, and expected stdout/stderr plus filters decide pass/fail.

## Risks
Risks include host/platform specificity, nondeterministic kernel values, compiler optimization changing the intended operation, and expected-output fragility when libc or kernel behavior changes. Inline assembly also risks register-constraint mistakes or unsupported assembler syntax on non-target toolchains.

## Test/Build Signals
Build signals are successful compilation with the platform flags in the surrounding Makefile and no missing local headers. Test signals are stable exit status and expected output under the Valgrind none tool. For ARM64 instruction tests, matching printed vector/register blocks are the primary behavioral signal.
