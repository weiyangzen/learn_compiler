# Research: sources/valgrind/none/tests/solaris/context_link.c

## Purpose
Tests correct simulation of `ucontext_t.uc_link` when switching to a made context and returning from it.

## Important APIs/Data Structures
Function `print_value(int)` prints the supplied value. `main()` uses `ucontext_t uc`, a stack buffer, and a volatile `done` guard around `getcontext`, `makecontext`, and `setcontext`.

## Control Flow
First pass captures current context, configures an alternate stack and `print_value(42)`, then calls `setcontext`. When `print_value` returns, execution resumes after `getcontext` with `done` set and exits 0.

## Dependencies
Depends on assert, stdio, and ucontext headers.

## Integration Points
Solaris context-switch regression for Valgrind's ucontext emulation and return-link handling.

## Risks
`makecontext` function-pointer casting is inherently non-portable but conventional for this API. Stack buffer size and alignment must be sufficient.

## Test/Build Signals
Passing output is `Value is 42.` followed by clean exit. Reaching the final `assert(0)` indicates bad context return behavior.
