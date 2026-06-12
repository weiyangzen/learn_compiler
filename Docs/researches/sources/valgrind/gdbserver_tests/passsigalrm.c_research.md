# Research: sources/valgrind/gdbserver_tests/passsigalrm.c

## Purpose
Signal-handling fixture for testing GDB/Valgrind pass-through behavior for `SIGALRM` and realtime signals.

## Important APIs/Data Structures
Uses `sigaction`, `kill`, `SIGALRM`, `SIGRTMIN` or fallback `SIGUSR1`, counters `sigalrm_received` and `sigrtmin_received`, and a `breakme` variable for debugger breakpoints.

## Control Flow
The program installs a `SIGALRM` handler, sends itself SIGALRM twice and checks the counter, calls `system("../tests/true")`, increments `breakme`, installs a realtime-signal handler, sends itself that signal, checks receipt, and returns.

## Dependencies
Depends on POSIX signal APIs, `system`, and the `../tests/true` helper. On platforms without `SIGRTMIN`, the file maps it to `SIGUSR1`.

## Integration Points
Used by gdbserver signal-passing tests with `filter_passsigalrm` to stabilize GDB's realtime signal numbering.

## Risks
Signal delivery semantics and GDB stop/pass settings are platform-sensitive. The `system` call introduces an extra child process, which is intentional but can interact with debugger follow-fork settings.

## Test/Build Signals
Expected stderr reports successful first and second SIGALRM delivery and successful realtime signal delivery.
