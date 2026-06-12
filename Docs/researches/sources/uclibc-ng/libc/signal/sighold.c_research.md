# Research: sources/uclibc-ng/libc/signal/sighold.c

## Purpose
Implements XSI `sighold`, adding one signal to the caller signal mask.

## Important APIs/Data Structures
`sighold(int sig)` reads the current mask, calls public `sigaddset`, and installs the new mask with `sigprocmask(SIG_SETMASK)`.

## Control Flow
The function first retrieves current mask, relies on `sigaddset` for range validation, then writes the updated mask.

## Dependencies
Depends on `<signal.h>` and `<stddef.h>`.

## Integration Points
Higher-level compatibility API built on POSIX `sigprocmask`; error behavior is inherited from `sigaddset` and `sigprocmask`.

## Risks
There is a read-modify-write race if multiple threads manipulate masks concurrently; signal-number errors must propagate from `sigaddset`.

## Test/Build Signals
Tests should verify a valid signal becomes blocked and invalid signal numbers return `-1`.
