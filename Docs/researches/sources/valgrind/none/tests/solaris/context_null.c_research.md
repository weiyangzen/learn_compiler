# Research: sources/valgrind/none/tests/solaris/context_null.c

## Purpose
Tests that setting a NULL context through the Solaris `SYS_context` syscall exits the current thread rather than returning.

## Important APIs/Data Structures
`main()` calls `syscall(SYS_context, SETCONTEXT, NULL)` and then has an unreachable `assert(0)`.

## Control Flow
There is a single syscall path. Correct behavior never reaches the assertion.

## Dependencies
Depends on assert, sys/syscall, and ucontext headers for `SETCONTEXT`.

## Integration Points
Solaris context syscall regression for Valgrind's syscall emulation and thread-exit behavior.

## Risks
The test is Solaris-specific and intentionally expects nonlocal control flow. On unsupported systems it will not build or will fail at constants/syscall semantics.

## Test/Build Signals
Passing signal is clean thread/process exit before the assertion. Reaching `assert(0)` is a failure.
