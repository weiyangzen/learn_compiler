# Research: sources/uclibc-ng/librt/rt_stubs.c

## Purpose

`rt_stubs.c` provides ENOSYS stubs for realtime APIs when kernel syscalls are unavailable and stubs are enabled.

## Important APIs/Data Structures

Important items are `rt_enosys_stub`, `make_stub`, and aliases for `mq_receive`, `mq_timedreceive`, `mq_send`, and `mq_timedsend` depending on syscall and advanced realtime configuration.

## Control Flow

When `__UCLIBC_HAS_STUBS__` is set, `make_stub` emits a link warning and a strong alias to a function that sets `errno = ENOSYS` and returns -1.

## Dependencies

It depends on errno, syscall availability macros, and alias/link-warning macros from the uClibc build environment.

## Integration Points

It integrates with `librt/Makefile.in` filtering and keeps ABI symbols available on targets without message-queue syscalls.

## Risks

Stubs can hide missing kernel support until runtime. Strong aliases must not collide with real implementations selected in the same build.

## Test/Build Signals

Signals are link warnings for stubbed functions and runtime `ENOSYS` returns in syscall-lacking configurations.
