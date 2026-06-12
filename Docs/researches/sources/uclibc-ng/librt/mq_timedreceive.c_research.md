# Research: sources/uclibc-ng/librt/mq_timedreceive.c

## Purpose

`mq_timedreceive.c` implements the POSIX message-queue API `mq_timedreceive` for Linux-backed `librt`.

## Important APIs/Data Structures

Important APIs/data structures are `mq_timedreceive`, `mqd_t`, `struct mq_attr`, optional `struct sigevent`, and the corresponding Linux `mq_*` syscall wrapper macros.

## Control Flow

The control flow defines a non-cancel syscall body, chooses `mq_timedreceive_time64` when configured, and exposes a cancellable wrapper. The implementation is compiled only when the relevant message-queue syscall macro is available.

## Dependencies

Dependencies include `<mqueue.h>`, `<sys/syscall.h>`, errno handling, cancellation helpers for timed send/receive, and optional time64 conversion helpers.

## Integration Points

The file integrates POSIX mqueue functions with Linux kernel mqueue syscalls and with `rt_stubs.c` when syscalls are unavailable.

## Risks

Risks include POSIX/kernel name convention mismatches, unsupported `SIGEV_THREAD`, cancellation behavior around blocking timed operations, and time64 ABI selection.

## Test/Build Signals

Tests should exercise successful `mq_timedreceive` calls, invalid names where applicable, unavailable-syscall builds, and blocking/cancellation behavior for timed operations.
