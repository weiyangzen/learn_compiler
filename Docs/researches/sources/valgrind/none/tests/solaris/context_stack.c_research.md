# Research: sources/valgrind/none/tests/solaris/context_stack.c

## Purpose
Tests Solaris active-stack reporting and alternate-signal-stack handling through `getustack`, `sigaltstack`, and a SA_ONSTACK handler.

## Important APIs/Data Structures
Global `altstack_map[8096]` provides alternate stack storage; `sp` points to the current user stack descriptor. `sighandler()` asserts that `sp` describes the alternate stack with `SS_ONSTACK`.

## Control Flow
`main()` obtains the current stack via `getustack`, verifies a local variable lies within it, saves it, installs a SA_ONSTACK SIGUSR1 handler, sets an alternate stack, raises SIGUSR1, then verifies the original stack descriptor is restored.

## Dependencies
Depends on assert, signal, stdio, and ucontext headers. Uses Solaris-specific `getustack` behavior.

## Integration Points
Solaris regression for Valgrind's stack metadata and alternate signal stack simulation.

## Risks
Pointer comparisons against stack bounds assume descriptor accuracy and conventional stack mapping. Assertion failures are the only diagnostics beyond perror setup errors.

## Test/Build Signals
Passing run exits 0 with no assertion output. Failures indicate active-stack tracking or alternate-stack flag restoration problems.
