# Research: sources/newlib-cygwin/newlib/libc/string/bcopy.c

## Purpose
Copies bytes for the BSD `bcopy` compatibility entry point.

## Important APIs/Data Structures
Primary symbol(s): `bcopy`. Included interfaces: `string.h`, `strings.h`.

## Control Flow
Delegates to `memmove`, preserving behavior for overlapping regions even though the historical argument order is source then destination.

## Dependencies
Depends only on interfaces visible from its includes (`string.h`, `strings.h`).

## Integration Points
Integrated as a compatibility shim over neighboring libc primitives, keeping historical BSD/GNU entry points available without duplicating core logic.

## Risks
The main risk is semantic drift from the delegated routine, especially argument order, return value, and whether overlap or empty inputs are supported.

## Test/Build Signals
Smoke tests should compare behavior with the delegated standard routine and cover zero length, empty strings, and boundary values.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/bcopy.c` from work item `group_006663`. The source has 32 line(s); extracted symbols: `bcopy`.
