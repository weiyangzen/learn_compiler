# Research: sources/valgrind/none/tests/x86/badseg.c

## Purpose
Triggers a bad x86 segment access and reports SIGSEGV siginfo fields.

## Important APIs/Data Structures
`sigaction` with `SA_SIGINFO`, `SIGSEGV`, and inline assembly loading `%fs` then reading `%fs:0` are central.

## Control Flow
`main` installs the handler, executes `mov %1, %%fs; mov %%fs:0, %0` with selector 4, and the handler prints signal number, code, and fault address before exiting.

## Dependencies
Depends on 32-bit x86 segmentation behavior and signal info reporting.

## Integration Points
Integrates with Valgrind guest segment fault emulation and siginfo construction.

## Risks
Segment selectors are platform-sensitive. The handler exits 0, so expected-output comparison is required to validate correctness.

## Test/Build Signals
Expected stdout is the normalized siginfo line rather than a normal `val=` print.
