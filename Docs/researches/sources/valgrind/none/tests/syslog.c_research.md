# Research: sources/valgrind/none/tests/syslog.c

## Purpose
Exercises `syslog()` because macOS historically needed a suppression for its internal behavior.

## Important APIs/Data Structures
`syslog`, `LOG_USER`, and `LOG_DEBUG` are the important APIs.

## Control Flow
`main` sends one debug-level user log message and exits.

## Dependencies
Depends on system syslog libc implementation.

## Integration Points
Integrates with Valgrind suppression and platform-noise tests, especially Darwin.

## Risks
Runtime side effects go to the system logging path and can vary by platform. The test does not assert locally.

## Test/Build Signals
Build and exit 0 are the local signals; the harness checks for absence of unsuppressed Valgrind noise.
