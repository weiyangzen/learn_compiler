# Research: sources/uclibc-ng/libc/misc/time/strptime_l.c

## Purpose

`strptime_l.c` selects the explicit-locale time-parsing branch from the shared time implementation.

## Important APIs and Data Structures

The file defines `L_strptime_l` and `__UCLIBC_DO_XLOCALE` before including `time.c`. The selected public or internal API is `strptime_l`; the implementation body is supplied by the shared `time.c` source, which is outside this worker's listed files.

## Control Flow

At build time the preprocessor selects only the `L_strptime_l` branch from `time.c`. Runtime control flow belongs to the selected xlocale-aware parsing branch in `time.c`, with locale state supplied explicitly by the caller.

## Dependencies

It depends on the shared time implementation include contract, the public time headers used by that implementation, and the build selection in `libc/misc/time/Makefile.in`.

## Integration Points

This wrapper creates one translation unit and object for the selected time symbol so the build can avoid compiling every time API into one object.

## Risks

The wrapper itself can fail only through macro/include mismatch. Behavioral risks for date conversion, timezone state, locale state, and formatting/parsing live in the selected shared implementation branch, which was not inspected for this report.

## Test/Build Signals

Build signals are successful compilation of this wrapper and an object exporting or providing `strptime_l` without unrelated `time.c` branches.
