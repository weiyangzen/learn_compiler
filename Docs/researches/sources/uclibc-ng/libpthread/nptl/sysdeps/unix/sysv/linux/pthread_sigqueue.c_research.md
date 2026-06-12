# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/pthread_sigqueue.c

## Purpose
Implements thread-aware signal delivery routine `pthread_sigqueue.c` using Linux process/thread IDs and NPTL internal signal restrictions.

## Important APIs/Data Structures
Exposes/implements `pthread_sigqueue`.

## Control Flow
The function validates the pthread descriptor/TID, rejects NPTL-reserved signals, and performs a thread-directed `tgkill`/queued signal syscall using the process PID and target TID.

## Dependencies
Includes `<errno.h>`, `<signal.h>`, `<string.h>`, `<unistd.h>`, `<pthreadP.h>`, `<tls.h>`, `<sysdep.h>`, `<bits/kernel-features.h>`. Depends on Linux syscall wrappers from `sysdep.h` and NPTL thread descriptors from `pthreadP.h`/TLS headers where present.

## Integration Points
Backs exported pthread signal APIs and internal signal delivery while preserving NPTL reserved signal use.

## Risks
Reserved signals must remain blocked from public APIs, and stale or cleared TIDs must map to `ESRCH` rather than accidental delivery or confusing kernel errors.

## Test/Build Signals
Runtime signals should cover valid thread signal delivery, reserved signal rejection, stale thread IDs, queued sigval delivery, and raise-to-self behavior.
