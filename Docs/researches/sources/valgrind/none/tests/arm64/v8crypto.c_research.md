# Research: sources/valgrind/none/tests/arm64/v8crypto.c

## Purpose
Exercises ARMv8 crypto instructions, especially AES and SHA-family vector operations, via the shared SIMD macro harness.

## Important APIs/Data Structures
Important local APIs/data structures include functions `main`. Includes are `stdio.h`, `assert.h`, `string.h`, `simd.h`. Vector data is represented as deterministic `V128` byte-lane unions or through the shared SIMD harness.

## Control Flow
Control flow starts from the file entry point, sets up deterministic inputs, invokes the narrow operation under test, then prints or exits with a status that the Valgrind regression harness can compare.

## Dependencies
Dependencies are the platform C/C++ runtime, headers `stdio.h`, `assert.h`, `string.h`, `simd.h`, and Valgrind none-test `.vgtest` metadata outside this source file. It also depends on AArch64 compiler and hardware/translator support for the instruction class under test.

## Integration Points
Integration point is the Valgrind none regression suite: Automake builds the program, `.vgtest` files run it under the none tool, and expected stdout/stderr plus filters decide pass/fail. For SIMD tests, `simd.h` supplies shared generators and printers so instruction-specific files remain compact.

## Risks
Risks include host/platform specificity, nondeterministic kernel values, compiler optimization changing the intended operation, and expected-output fragility when libc or kernel behavior changes.

## Test/Build Signals
Build signals are successful compilation with the platform flags in the surrounding Makefile and no missing local headers. Test signals are stable exit status and expected output under the Valgrind none tool. For ARM64 instruction tests, matching printed vector/register blocks are the primary behavioral signal.
