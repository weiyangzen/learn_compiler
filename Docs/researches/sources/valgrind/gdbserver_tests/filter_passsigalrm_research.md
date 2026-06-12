# Research: sources/valgrind/gdbserver_tests/filter_passsigalrm

## Purpose
Normalizes GDB output for the pass-SIGALRM test by hiding system-specific realtime signal numbers.

## Important APIs/Data Structures
Delegates first to local `filter_gdb`, then applies a `sed` substitution that rewrites `SIG<number>, Real-time event <number>` to stable placeholder text.

## Control Flow
Input is filtered through generic GDB normalization and then the realtime signal diagnostic is rewritten in a single stream pass.

## Dependencies
Depends on POSIX shell, `dirname`, `sed`, and generated/local `filter_gdb`.

## Integration Points
Used by the `nlpasssigalrm` or related signal-passing gdbserver tests to compare expected GDB output across platforms.

## Risks
The substitution pattern matches one exact sentence form. GDB wording changes can reintroduce nondeterministic signal numbers.

## Test/Build Signals
Passing output contains `SIGxx, Real-time event xx` instead of platform-specific realtime signal values.
