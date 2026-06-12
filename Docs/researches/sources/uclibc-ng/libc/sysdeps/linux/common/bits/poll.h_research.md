# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/poll.h

## Purpose
Defines common Linux/uClibc poll event constants for use behind the public header guarded by `_SYS_POLL_H`. In this subset it supplies `POLL*` event and flag bits.

## Important APIs/Data Structures
Important extracted symbols include `POLLIN`, `POLLPRI`, `POLLOUT`, `POLLRDNORM`, `POLLRDBAND`, `POLLWRNORM`, `POLLWRBAND`, `POLLMSG`, `POLLREMOVE`, `POLLRDHUP`, `POLLERR`, `POLLHUP`, `POLLNVAL`.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_SYS_POLL_H`, `__USE_XOPEN`, `__USE_GNU`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are none extracted. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

