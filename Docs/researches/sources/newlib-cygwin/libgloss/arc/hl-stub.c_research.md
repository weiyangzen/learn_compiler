# Research: sources/newlib-cygwin/libgloss/arc/hl-stub.c

## Purpose

`hl-stub.c` supplies miscellaneous process and filesystem stubs for the ARC hostlink runtime.

## Important APIs and Data Structures

Important APIs are `_kill`, `_getpid`, `_stat`, `_link`, `_getentropy`, and ARC64-only `_fstat`. It uses `__MYPID` from `glue.h` and libc calls `open`, `fstat`, and `close` to synthesize `stat`.

## Control Flow

`_kill` exits only when pid equals `__MYPID`; otherwise it returns `ENOSYS`. `_getpid` returns `__MYPID`. ARC64 `_fstat` reports a character device because compatible hostlink fstat is unavailable. `_stat` opens the path read-only, calls `fstat`, closes it, and preserves errno from `fstat`.

## Dependencies

It depends on errno, unistd, stat/fcntl headers, and the hostlink file APIs supplied by other `hl_*` files.

## Integration Points

This file fills gaps around the generated hostlink syscall wrappers in `libhl.a` and keeps libc linkable on ARC and ARC64 hostlink configurations.

## Risks

The `_stat` implementation changes semantics for files that cannot be opened read-only. ARC64 fstat returns generic character-device metadata rather than host file metadata.

## Test and Build Signals

Build signals are resolved `_kill`, `_getpid`, `_stat`, `_link`, and `_getentropy` symbols. Runtime tests should cover self-kill exit, non-self `ENOSYS`, and errno preservation in `_stat`.
