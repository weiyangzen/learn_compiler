# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/raise.c

## Purpose
Implements thread-aware signal delivery routine `raise.c` using Linux process/thread IDs and NPTL internal signal restrictions.

## Important APIs/Data Structures
Exposes/implements `raise`.

## Control Flow
The process-local raise path sends the requested signal to the current thread using thread-directed kernel signaling, preserving errno-style syscall error behavior.

## Dependencies
Includes `<errno.h>`, `<limits.h>`, `<signal.h>`, `<sysdep.h>`, `<internal-signals.h>`. Depends on Linux syscall wrappers from `sysdep.h` and NPTL thread descriptors from `pthreadP.h`/TLS headers where present.

## Integration Points
Backs exported pthread signal APIs and internal signal delivery while preserving NPTL reserved signal use.

## Risks
Reserved signals must remain blocked from public APIs, and stale or cleared TIDs must map to `ESRCH` rather than accidental delivery or confusing kernel errors.

## Test/Build Signals
Runtime signals should cover valid thread signal delivery, reserved signal rejection, stale thread IDs, queued sigval delivery, and raise-to-self behavior.
