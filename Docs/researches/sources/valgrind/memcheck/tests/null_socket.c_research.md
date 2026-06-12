# Research: sources/valgrind/memcheck/tests/null_socket.c

## Purpose
Regression test ensuring socket syscalls accept null optional buffers without spurious Valgrind errors.

## Important APIs/data structures
Uses `accept`, `recvfrom`, and `getsockopt` with null pointer arguments and invalid or minimal file descriptors.

## Control flow
Calls each socket API with null optional output buffers and prints a message only if a call unexpectedly succeeds.

## Dependencies
Depends on POSIX socket headers and libc wrappers.

## Integration points
Targets Memcheck syscall wrappers for socket APIs where null pointers are legitimate when paired with null or zero lengths.

## Risks
The calls are expected to fail natively due to bad descriptors or arguments; the test is about avoiding false memory diagnostics.

## Test/build signals
Normal stdout should be empty. Memcheck should not complain solely because optional socket buffers are null.
