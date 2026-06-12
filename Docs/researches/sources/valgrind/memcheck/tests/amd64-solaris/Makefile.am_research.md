# Research: sources/valgrind/memcheck/tests/amd64-solaris/Makefile.am

## Purpose
Automake manifest for amd64 Solaris Memcheck tests covering signal context propagation and Solaris-specific syscall scalar handling.

## Important APIs/Data Structures
Defines `filter_stderr`, expected files for `context_fpu`, `context_gpr`, `context_rflags`, `context_rflags2`, `context_sse`, `ldsoexec`, and `scalar`, and builds those programs. It applies `@FLAG_M64@` plus uninitialized-warning suppressions where tests deliberately propagate undefined register values.

## Control Flow
Includes shared rules, distributes Solaris-specific expectations, builds context and syscall tests, and gives `scalar` an include path to `../solaris`.

## Dependencies
Depends on Solaris headers such as `ucontext.h`/`sys/regset.h`, shared Automake rules, and configure/compiler flags.

## Integration Points
Selected by the platform conditional for amd64 Solaris. The tests validate how Memcheck models register state through Solaris signal delivery and syscall wrappers.

## Risks
These tests are deeply ABI-sensitive: register names, `ucontext_t` layout, and floating-point state structures differ across Solaris variants. Warning flags are required because undefined values are part of the test oracle.

## Test/Build Signals
Signals include successful 64-bit Solaris builds and matching stdout/stderr expectations for context propagation tests.
