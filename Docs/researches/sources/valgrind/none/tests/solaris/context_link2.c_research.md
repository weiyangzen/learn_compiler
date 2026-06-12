# Research: sources/valgrind/none/tests/solaris/context_link2.c

## Purpose
Tests `uc_link` values observed from `getcontext()` inside and outside a SA_SIGINFO signal handler.

## Important APIs/Data Structures
`sighandler()` calls `getcontext()` and asserts the returned `uc_link` equals the third signal-handler argument. `main()` asserts normal contexts have NULL `uc_link`, installs the handler, raises SIGUSR1, then checks NULL again.

## Control Flow
The program performs pre-signal context check, signal-handler context check, and post-signal context check, exiting 0 if all assertions hold.

## Dependencies
Depends on assert, signal, stdio, and ucontext headers.

## Integration Points
Solaris signal/ucontext regression for Valgrind's context metadata inside delivered signal frames.

## Risks
Assertion failures abort the process. The test assumes Solaris semantics where the handler's third argument is comparable to `uc_link` from `getcontext()` inside the handler.

## Test/Build Signals
Passing run exits with no output. Any assertion or perror output indicates signal-context integration failure.
