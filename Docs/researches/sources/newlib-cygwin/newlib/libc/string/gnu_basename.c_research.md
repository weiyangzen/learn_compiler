# Research: sources/newlib-cygwin/newlib/libc/string/gnu_basename.c

## Purpose
Implements the GNU basename variant exported from `<string.h>` when basename support is enabled.

## Important APIs/Data Structures
Primary symbol(s): `__gnu_basename`. Included interfaces: `string.h`.

## Control Flow
Finds the last slash with `strrchr` and returns the following byte, without modifying the input string.

## Dependencies
Depends only on interfaces visible from its includes (`string.h`).

## Integration Points
Integrated as a compatibility shim over neighboring libc primitives, keeping historical BSD/GNU entry points available without duplicating core logic.

## Risks
The main risk is semantic drift from the delegated routine, especially argument order, return value, and whether overlap or empty inputs are supported.

## Test/Build Signals
Smoke tests should compare behavior with the delegated standard routine and cover zero length, empty strings, and boundary values.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/gnu_basename.c` from work item `group_006663`. The source has 25 line(s); extracted symbols: `__gnu_basename`.
