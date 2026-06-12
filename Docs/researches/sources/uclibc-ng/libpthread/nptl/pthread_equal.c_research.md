# Research: sources/uclibc-ng/libpthread/nptl/pthread_equal.c

## Purpose
Compares two pthread identifiers for equality.

## Important APIs/Data Structures
`__pthread_equal`/`pthread_equal`.

## Control Flow
Returns whether the two `pthread_t` values are bitwise equal.

## Dependencies
Depends on `pthreadP.h`, TLS access to the current thread descriptor, and the shared cancellation/concurrency globals where applicable.

## Integration Points
These are leaf POSIX APIs consumed directly by applications and by runtime libraries expecting pthread symbols during static or shared linking.

## Risks
The descriptor-as-`pthread_t` representation must remain consistent. Cancellation and exit paths are non-returning and must preserve cleanup semantics.

## Test/Build Signals
Tests should cover expected return values, alias visibility, cancellation behavior where applicable, and interaction with created threads.
