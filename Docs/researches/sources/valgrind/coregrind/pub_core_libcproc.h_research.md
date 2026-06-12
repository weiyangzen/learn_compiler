# Research: sources/valgrind/coregrind/pub_core_libcproc.h

## Purpose
Declares process-related libc wrappers and environment constants used by Valgrind startup, child tracing, self-hosting, and cache maintenance.

## Important APIs/Data Structures
Defines `VALGRIND_LIB`, `VALGRIND_OPTS`, and `VALGRIND_LAUNCHER` with inner-Valgrind variants. Exports environment mutation/clone helpers, `getgroups`, `ptrace`, atfork hooks, FreeBSD `sysctlbyname`/`is32on64`/`auxv`, and cache invalidation/flush calls.

## Control Flow
Startup and exec paths inspect environment variables, modify env arrays, run atfork hooks around fork, and perform process syscalls through wrappers.

## Dependencies
Includes `config.h` and `pub_tool_libcproc.h`.

## Integration Points
Interacts with command-line extras, launcher recursion, child process tracing, gdbserver ptrace setup, code cache coherency, and platform sysctl handling.

## Risks
Environment functions must honor ownership of read-only versus allocated strings. Inner/outer variable names must stay distinct. Cache maintenance must be correct on architectures requiring explicit invalidation.

## Test/Build Signals
Tests should cover env insertion/removal/clone, inner-Valgrind environment separation, fork hooks, ptrace wrappers, FreeBSD auxv/sysctl paths, and instruction cache coherence after code generation.
