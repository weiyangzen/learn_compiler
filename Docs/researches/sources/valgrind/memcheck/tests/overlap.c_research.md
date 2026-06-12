# Research: sources/valgrind/memcheck/tests/overlap.c

## Purpose

`overlap.c` verifies Memcheck's overlap detection for C string and memory functions, while also checking normal `strcpy`, `strncpy`, `strcat`, and `strncat` output behavior around boundary lengths.

## Important APIs and Data Structures

The file uses global buffer `char b[50]`, local buffers `x[100]` and `a[]`, and helpers `reset_b` and `reset_b2`. Library calls under test include `memcpy`, `strncpy`, `strcpy`, `strcat`, and `strncat`.

## Control Flow

`main` initializes `x` with nonzero bytes followed by terminators, then runs overlapping and non-overlapping copy cases in both source-before-destination and destination-before-source directions. It resets and prints `b` across copy/concat length variants, then deliberately performs overlapping `strncat` calls and finishes with a short-source `strncpy` case that should not warn.

## Dependencies

It depends only on `string.h` and `stdio.h`. Memcheck observes intercepted libc functions; the test itself does not call Valgrind client requests.

## Integration Points

The integration point is Memcheck's replacement/wrapper layer for libc memory and string functions. Expected stdout captures string contents, while expected stderr captures overlap reports.

## Risks

Some overlapping string operations are undefined behavior and may vary across libc implementations. The commented-out `strcpy(x+20, x)` case documents an overlap shape that can run forever, so it must remain disabled.

## Test and Build Signals

Signals are deterministic stdout for the buffer-print sections and a bounded set of Memcheck overlap diagnostics. A regression would be either missing overlap reports, duplicate suppressed reports, or false warnings for the final short `strncpy`.
