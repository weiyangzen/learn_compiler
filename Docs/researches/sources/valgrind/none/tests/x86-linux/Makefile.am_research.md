# Research: sources/valgrind/none/tests/x86-linux/Makefile.am

## Purpose
Defines the Automake harness for 32-bit x86 Linux none-tests.

## Important APIs/Data Structures
`EXTRA_DIST`, `check_PROGRAMS`, `dist_noinst_SCRIPTS`, and `AM_*FLAGS` are central.

## Control Flow
The makefile includes shared rules, distributes expected outputs and `.vgtest` files, builds `bug345887`, prefixed CET/NOP tests, `hang`, `seg_override`, and `sigcontext`, and applies 32-bit MMX/SSE flags.

## Dependencies
Depends on `Makefile.tool-tests.am`, x86 32-bit compiler support, and configured MMX/SSE flags.

## Integration Points
Integrates Linux-specific x86 syscall, signal, segmentation, and decoder regressions into the common suite.

## Risks
Adding tests here requires matching expected-output distribution entries and platform flags. Unsupported 32-bit multilib environments will fail at build time.

## Test/Build Signals
Build signal is compilation of all listed `check_PROGRAMS` and installation of `filter_stderr` for the harness.
