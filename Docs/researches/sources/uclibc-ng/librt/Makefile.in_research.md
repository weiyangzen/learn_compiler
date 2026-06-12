# Research: sources/uclibc-ng/librt/Makefile.in

## Purpose

`librt/Makefile.in` selects and builds POSIX realtime library sources for uClibc-ng.

## Important APIs/Data Structures

Important variables include `CFLAGS-librt`, `librt_DIR`, `librt_OUT`, `librt_SRC`, `librt_filter_SRC`, `librt_OBJ`, `librt-a-y`, `librt-so-y`, and `librt-dep-y`.

## Control Flow

The make logic collects all `*.c` files, filters timer/message-queue/spawn/stub/DSO sources based on thread, realtime, stub, and no-thread configuration, then emits archive and shared-object object lists with PIC handling.

## Dependencies

It depends on uClibc configuration variables such as `UCLIBC_HAS_THREADS_NATIVE`, `UCLIBC_HAS_ADVANCED_REALTIME`, `UCLIBC_HAS_STUBS`, `HAS_NO_THREADS`, and `DOPIC`.

## Integration Points

This file is the build integration point for `clock_*`, `mq_*`, `timer_*`, `shm_*`, and `posix_spawn*` implementations in `librt`.

## Risks

Configuration filters can silently omit APIs or include stubs. Adding a new source without considering these filters can expose unsupported syscalls or duplicate libc symbols.

## Test/Build Signals

Signals include correct `librt` source lists under each configuration, successful archive/shared builds, and clean removal of generated object/archive files.
