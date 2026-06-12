# Research: sources/uclibc-ng/libc/misc/time/_time_localtime_tzi.c

## Purpose

`_time_localtime_tzi.c` selects the internal localtime-with-timezone-info helper branch from the shared time implementation.

## Important APIs and Data Structures

The file defines `L__time_localtime_tzi` before including `time.c`. The selected public or internal API is `_time_localtime_tzi`; the implementation body is supplied by the shared `time.c` source, which is outside this worker's listed files.

## Control Flow

At build time the preprocessor selects only the `L__time_localtime_tzi` branch from `time.c`. Runtime control flow belongs to the selected branch in the included shared implementation.

## Dependencies

It depends on the shared time implementation include contract, the public time headers used by that implementation, and the build selection in `libc/misc/time/Makefile.in`.

## Integration Points

This wrapper creates one translation unit and object for the selected time symbol so the build can avoid compiling every time API into one object.

## Risks

The wrapper itself can fail only through macro/include mismatch. Behavioral risks for date conversion, timezone state, locale state, and formatting/parsing live in the selected shared implementation branch, which was not inspected for this report.

## Test/Build Signals

Build signals are successful compilation of this wrapper and an object exporting or providing `_time_localtime_tzi` without unrelated `time.c` branches.
