# Research: sources/valgrind/gdbserver_tests/gone.c

## Purpose
Fixture for testing how gdbserver reports inferiors that terminate by normal return, explicit exit, or signal.

## Important APIs/Data Structures
Uses command-line argument strings `exit` and `abort`, `kill(getpid(), SIGABRT)`, `exit(1)`, and stderr progress messages.

## Control Flow
The program prints `starting ...`, checks optional mode, exits with code 1 for `exit`, sends itself `SIGABRT` for `abort`, or prints `returning ...` and returns zero by default.

## Dependencies
Depends on C runtime, POSIX signals, and string comparison.

## Integration Points
Used by `nlgone_*` gdbserver tests to validate debugger-visible termination modes.

## Risks
Signal behavior and resulting debugger messages vary by platform and require filtering/expected-file variants.

## Test/Build Signals
Expected signals are deterministic stderr progress lines and the requested termination mode.
