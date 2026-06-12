# Research: sources/uclibc-ng/libc/termios/cfsetspeed.c

## Purpose

Implements BSD `cfsetspeed`, accepting either symbolic baud constants or numeric baud values and setting input/output speeds together.

## Important APIs/Data Structures

Defines `struct speed_struct` and a static `speeds[]` table mapping numeric rates to `B*` constants. Calls `cfsetispeed` and `cfsetospeed`.

## Control Flow

When `__USE_BSD` is enabled, the function scans `speeds[]`, matches either internal or numeric value, sets both speeds, and returns zero; if no match is found it sets `EINVAL` and returns `-1`.

## Dependencies

Depends on `<termios.h>`, `<errno.h>`, `<stddef.h>`, and available `B*` baud macros.

## Integration Points

Integrated with termios speed helpers and BSD-compatible application code.

## Risks

The static table must stay consistent with architecture termios constants. Duplicate or missing rates can affect accepted inputs.

## Test/Build Signals

Signals are feature-macro build coverage and tests for valid symbolic/numeric rates plus invalid speed `EINVAL`.
