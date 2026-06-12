# Research: sources/valgrind/memcheck/tests/x86/sse_memory.c

## Purpose
This large generated-style test verifies that SSE/SSE2 instructions read only the memory bytes required by their operand form and produce stable results under Valgrind.

## Important APIs and Data Structures
It defines 128-bit byte arrays `V128`, argument structs `RRArgs` and `RMArgs`, pseudo-random data generation helpers, display helpers, and macros `Wrapper_RegReg`, `Wrapper_RegMem`, and `TEST_INSN`. Result masks such as `AllMask`, `ApproxPS`, and `ApproxSS` hide unstable approximate bits.

## Control Flow
Each `TEST_INSN` expands into register-register and register-memory wrappers plus a `do_<insn>` function that runs five random register-register cases and five memory-operand cases. `main` accepts `sse1`, `sse2`, or `all`, then calls the generated `do_*` functions for the selected instruction group.

## Dependencies
It depends on x86 SSE/SSE2 instructions, aligned allocation from `tests/malloc.h`, libc string/printf functions, and the Makefile's MMX/SSE compiler flags.

## Integration Points
Separate `.vgtest` entries run the binary for SSE1 and SSE2 expected stdout files. The test gives VEX instruction semantics and Memcheck memory-read checking broad instruction coverage.

## Risks
CPU feature availability, instruction-set selection, random seed stability, and expected-output size make this test brittle. Some instructions are commented out because they are duplicated, unsupported, or unsuitable.

## Test/Build Signals
Passing output is a deterministic trace of `r` and `m` cases for selected instructions, matching `sse1_memory.stdout.exp` or `sse2_memory.stdout.exp`.
