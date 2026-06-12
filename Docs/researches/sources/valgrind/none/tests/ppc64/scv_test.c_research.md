# Research: sources/valgrind/none/tests/ppc64/scv_test.c

## Purpose
`scv_test.c` validates Valgrind handling of the PowerISA 3.0 `scv` system-call instruction while retaining a baseline check for the traditional `sc` instruction. It calls `gettid` through both mechanisms when the hardware advertises `scv`, and reports success if both paths return nonnegative syscall results.

## Important APIs/data structures
The key macros are `INTERNAL_SYSCALL_SC` and `INTERNAL_SYSCALL_SCV`. Both bind C variables to PowerPC syscall registers `r0`, `r3` through `r8`, issue inline assembly, and return the syscall result from `r3` after applying the calling convention. `ASM_INPUT_0` supplies the zero-argument input constraint. `PPC_FEATURE2_SCV` defines the HWCAP2 bit used to gate the `scv` execution path.

## Control flow
When `HAS_ISA_3_00` is defined, `main` first invokes `gettid` through `sc`. A negative result prints an unexpected-failure message and exits with `-1`. It then calls `getauxval(AT_HWCAP2)`, checks `PPC_FEATURE2_SCV`, and only then issues the `scv 0` form. A negative `scv` result is treated as a test failure. If the feature macro is not defined at compile time, the test prints that ISA 3.0 was not detected and exits normally.

## Dependencies
The ISA-enabled branch depends on `<asm/unistd.h>` for `__NR_gettid`, `<sys/auxv.h>` for `getauxval` and `AT_HWCAP2`, GNU inline assembly, Linux ppc64 syscall conventions, and assembler support for `.machine power9` plus `scv`. The source includes standard integer and stdio/stdlib headers outside the feature guard.

## Integration points
This file is a Valgrind none-test executable used to check VEX decode/translation of `scv` and the runtime behavior of syscall return registers under Valgrind. Its output is intentionally small: either `Success`, a feature-skip message, or a failure diagnostic.

## Risks
Executing `scv` unconditionally on unsupported kernels or hardware would trap, so the runtime HWCAP2 gate is essential. The inline assembly has a broad clobber list because syscall instructions affect registers and condition state; weakening it risks compiler miscompilation. The fallback `sc` macro interprets the CR0 summary bit from `mfcr`, so bit positions must remain aligned with ppc64 Linux ABI expectations.

## Test/build signals
On ISA 3.0 builds without runtime `scv` support, success is still possible through the `sc` baseline and the final `Success` line. On non-ISA 3.0 builds, expected output is the skip line. Build failures indicate missing Linux ppc headers or assembler support; runtime failure messages indicate either syscall translation, register convention, or feature gating regressions.
