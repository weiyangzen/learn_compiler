# Research: sources/valgrind/memcheck/tests/arm64-linux/Makefile.am

## Purpose
This Automake file defines the arm64 Linux Memcheck scalar syscall argument test.

## Important APIs/Data Structures
It registers `filter_stderr`, `scalar.h`, `scalar.stderr.exp`, `scalar.vgtest`, and `check_PROGRAMS = scalar`. It adds 64-bit flags and suppresses uninitialized warnings for `scalar`.

## Control Flow
Automake includes common rules, distributes fixtures, builds `scalar`, and applies `@FLAG_M64@` plus target-specific warning suppression.

## Dependencies
It depends on the common tool-test Makefile, configure substitutions, and local `scalar.c`/`scalar.h`.

## Integration Points
The top-level suite enters this directory under `VGCONF_PLATFORMS_INCLUDE_ARM64_LINUX`. It connects the large arm64 syscall diagnostic test to the harness.

## Risks
The source intentionally uses undefined values heavily, so warning suppression is required. Platform gating must remain correct because syscall assumptions are Linux arm64 specific.

## Test/Build Signals
Successful build produces `scalar`; passing run matches `scalar.stderr.exp` after filtering.
