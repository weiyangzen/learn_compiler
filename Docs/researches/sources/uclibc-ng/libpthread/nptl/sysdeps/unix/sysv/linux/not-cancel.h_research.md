# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/not-cancel.h

## Purpose
- Defines non-cancellable syscall helpers for internal libc/libpthread paths that must not become cancellation points.

## Important APIs/Data Structures
- Provides helpers/macros such as non-cancellable close/read/write/open variants depending on configuration, used under names like `close_not_cancel_no_status`.

## Control Flow
- Header-only wrappers call raw syscalls or libc internals while deliberately bypassing pthread cancellation machinery.

## Dependencies
- Depends on syscall macros, cancellation infrastructure, errno behavior, and libc internal symbol visibility.

## Integration Points
- Used by code such as mqueue notification cleanup where cancellation during resource cleanup would corrupt internal state.

## Risks
- Using cancellable operations in cleanup paths can leak descriptors or leave locks held; using non-cancellable wrappers for public blocking APIs would violate POSIX cancellation expectations.

## Test/Build Signals
- Signals include cancellation tests around cleanup paths and link tests for all non-cancel helper symbols used by NPTL files.
