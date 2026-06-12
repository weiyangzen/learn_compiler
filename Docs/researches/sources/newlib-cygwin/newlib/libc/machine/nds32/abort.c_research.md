# Research: sources/newlib-cygwin/newlib/libc/machine/nds32/abort.c

## Purpose

`abort.c` is the NDS32 machine implementation of abnormal termination for MCU-style targets.

## Important APIs and Data Structures

The exported API is `void abort(void)`. It includes `<unistd.h>` and calls `_exit(1)` rather than raising `SIGABRT`.

## Control Flow

The function loops forever, invoking `_exit(1)` on each iteration so it never returns even if `_exit` unexpectedly does.

## Dependencies

It depends on the target providing `_exit`; no signal or stdio support is required.

## Integration Points

The file supplies the libc `abort` symbol selected by the NDS32 machine build.

## Risks

The behavior intentionally omits `SIGABRT`, so portable code relying on abort signal handlers will not behave as on hosted systems.

## Test and Build Signals

Build signals are a single `abort` symbol in NDS32 libc. Runtime signals are non-returning behavior and an `_exit(1)` call path.
