# Research: sources/valgrind/memcheck/tests/amd64-linux/Makefile.am

## Purpose
Automake manifest for Linux-specific amd64 Memcheck tests covering stack-below-SP access, DWARF CFA expression unwinding, SIGTRAP RIP handling, syscall scalar checks, and optional `reallocarray` behavior.

## Important APIs/Data Structures
Defines local filters (`filter_defcfaexpr`, `filter_scalar`, `filter_stderr`), `scalar.h`, expected `.vgtest`/`.exp` files, and programs `access_below_sp`, `defcfaexpr`, `int3-amd64`, `scalar`, plus `reallocarray` under `HAVE_REALLOCARRAY`. It assigns `defcfaexpr.S`, `@LDFLAG_NO_PIE@`, `@FLAG_M64@`, and warning suppressions.

## Control Flow
Shared rules are included first, then the manifest declares distribution files and check programs. Conditional logic adds `reallocarray`; per-target flags preserve hand-written assembly addresses and tolerate intentional undefined syscall inputs.

## Dependencies
Depends on GNU/Linux amd64 assembler/linker support, configure guards, and `Makefile.tool-tests.am`.

## Integration Points
Activated by the top-level amd64-linux platform conditional. Its filters normalize line numbers, paths, and standard Memcheck stderr for stable expected output.

## Risks
PIE linking would alter assumptions for hand-written assembly tests. Missing `HAVE_REALLOCARRAY` guard would fail on libc variants without the API. Scalar output is tied to syscall wrapper behavior.

## Test/Build Signals
Signals are successful builds of listed programs and harness matches for the distributed expected outputs.
