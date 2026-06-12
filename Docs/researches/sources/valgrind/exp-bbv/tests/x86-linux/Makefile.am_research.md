# Research: sources/valgrind/exp-bbv/tests/x86-linux/Makefile.am

## Purpose
Automake manifest for Linux-specific x86 exp-bbv tests.

## Important APIs/Data Structures
Declares `filter_stderr`, check programs `ll` and `clone_test`, expected files in `EXTRA_DIST`, source mappings, and static freestanding 32-bit linker/assembler flags via `@FLAG_M32@`.

## Control Flow
Shared test rules are included first. Automake then builds the two assembly programs and packages their `.vgtest` and expected result files for regression runs.

## Dependencies
Depends on Valgrind tool-test make infrastructure, x86 assembler, 32-bit support, static linking support, and `logo.include`.

## Integration Points
Connects the Linux-only clone/thread BBV fixture and the x86 Linux logo fixture into `make check`.

## Risks
`clone_test` depends on Linux `int 0x80` syscall behavior and static 32-bit linking. Systems without multilib/static support may fail at build time rather than at test comparison.

## Test/Build Signals
Healthy output is successful build of `ll` and `clone_test` and stable filtered stderr/post comparisons.
