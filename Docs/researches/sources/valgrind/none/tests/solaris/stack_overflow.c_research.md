# Research: sources/valgrind/none/tests/solaris/stack_overflow.c

## Purpose
Forces uncontrolled recursion so Valgrind emits a user-visible stack-overflow message at the single-line recursive call site.

## Important APIs/Data Structures
The only API is recursive `main`; it uses a volatile local array to consume stack and prevent optimization away.

## Control Flow
`main` allocates a 1000-int stack array, then recursively calls itself with a value derived from the current argv and argc until the stack overflows.

## Dependencies
Depends on normal process stack limits and Valgrind stack-overflow detection.

## Integration Points
Integrates with diagnostics expected-output matching for stack overflow on Solaris.

## Risks
The test intentionally never returns normally. Compiler optimization, tail-call elimination, or unusual stack limits could alter the failure shape, though the volatile array helps preserve frames.

## Test/Build Signals
Expected signal is a controlled stack-overflow diagnostic rather than an unexplained crash.
