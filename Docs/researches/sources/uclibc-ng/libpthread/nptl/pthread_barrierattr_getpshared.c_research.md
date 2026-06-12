# Research: sources/uclibc-ng/libpthread/nptl/pthread_barrierattr_getpshared.c

## Purpose
Returns the process-sharing setting for barrier attributes.

## Important APIs/Data Structures
`pthread_barrierattr_getpshared`; reads `struct pthread_barrierattr.pshared`.

## Control Flow
Casts the attr and stores the current `pshared` value.

## Dependencies
Depends on `pthreadP.h`, `struct pthread_barrierattr`, and POSIX pshared constants.

## Integration Points
Feeds barrier initialization code outside this listed set by carrying the pshared mode in the opaque attr object.

## Risks
The implementation is intentionally small; risk is mainly enum validation and private layout compatibility.

## Test/Build Signals
Tests should initialize, set/get private and shared modes, reject invalid values, and destroy attributes.
