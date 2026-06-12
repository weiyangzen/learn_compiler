# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/timerfd.cc

## Purpose

`timerfd.cc` implements Cygwin's public timerfd descriptor handler and the exported `timerfd_create`, `timerfd_settime`, and `timerfd_gettime` APIs. It wraps a `timerfd_tracker` allocated on the Cygwin heap and exposes Linux-style timerfd read, stat, duplication, ioctl, fork/exec, and close behavior.

## Important APIs/Data Structures

- `fhandler_timerfd` is the descriptor handler for `FH_TIMERFD`.
- `timerfd_tracker` performs the actual timer creation, arming, waiting, tick adjustment, handle access, reference tracking, and fork/exec repair.
- `timerfd_create()` validates clock ids and flags, allocates an fd, builds the device handler, and installs it in the fd table.
- `TFD_IOC_SET_TICKS` is supported through `ioctl()` to adjust the expiration counter.

## Control Flow

`fhandler_timerfd::timerfd()` allocates a `timerfd_tracker`, constructs it in-place, creates the underlying timer for `CLOCK_REALTIME`, `CLOCK_MONOTONIC`, or `CLOCK_BOOTTIME`, applies `TFD_NONBLOCK` and `TFD_CLOEXEC`, marks the handler as no-handle, assigns a unique inode, and stores the tracker pointer in `timerid`.

`settime()` and `gettime()` wrap tracker calls in structured exception handling for user-pointer faults and convert negative tracker errno returns into Cygwin errno. `read()` requires an eight-byte buffer, calls `timerfd_tracker::wait()` with the handler nonblocking flag, writes the expiration count, and returns exactly `sizeof(LONG64)` on success. Writes always fail with `EINVAL`. `dup()` calls the base duplicate path and increments tracker ownership. `fixup_after_fork()` and `fixup_after_exec()` repair or destroy tracker state depending on close-on-exec. `close()` destroys the tracker.

## Dependencies

The file depends on Cygwin fd allocation and device construction, `timerfd.h` for `timerfd_tracker`, signal/cancellation behavior inside tracker waits, Cygwin errno and structured exception handling, and public `<sys/timerfd.h>` constants.

## Integration Points

Timerfds integrate with Cygwin's fd table, `/proc/<pid>/fd` naming through `anon_inode:[timerfd]`, `fstat`, descriptor duplication, fork/exec lifecycle, close-on-exec handling, ioctl dispatch, and the exported Linux-compatible timerfd syscalls.

## Risks

The handler stores a heap pointer in `timerid`, so stale or corrupted handler state is protected only by SEH fault guards and tracker reference rules. Close-on-exec must destroy trackers only when the descriptor is actually closed during exec. Reads must preserve Linux semantics: buffer sizes below eight bytes are `EINVAL`, nonblocking waits return an errno from the tracker, and successful reads return a 64-bit expiration count. `TFD_TIMER_CANCEL_ON_SET` is accepted by `timerfd_settime()` flag validation but tracker behavior determines the final semantics.

## Test/Build Signals

Build signals include `timerfd_tracker` availability and exported C symbols. Runtime coverage should include invalid clock ids and flags, realtime/monotonic/boottime timers, one-shot and periodic timers, blocking and nonblocking reads, short read buffers, `settime` with and without old value, `gettime`, `TFD_IOC_SET_TICKS`, dup shared expiration behavior, fork inheritance, close-on-exec destruction, `fstat` mode/dev/inode values, and `/proc/fd` display name.
