# Research: sources/uclibc-ng/libpthread/nptl/pthread_barrierattr_setpshared.c

## Purpose
Sets barrier process-sharing mode.

## Important APIs/Data Structures
`pthread_barrierattr_setpshared`; writes `pshared`.

## Control Flow
Validates private/shared constants, stores the value, and returns `EINVAL` for unknown values.

## Dependencies
Depends on `pthreadP.h`, `struct pthread_barrierattr`, and POSIX pshared constants.

## Integration Points
Feeds barrier initialization code outside this listed set by carrying the pshared mode in the opaque attr object.

## Risks
The implementation is intentionally small; risk is mainly enum validation and private layout compatibility.

## Test/Build Signals
Tests should initialize, set/get private and shared modes, reject invalid values, and destroy attributes.
