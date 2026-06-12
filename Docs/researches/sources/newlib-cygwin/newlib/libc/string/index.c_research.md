# Research: sources/newlib-cygwin/newlib/libc/string/index.c

## Purpose
Provides the BSD `index` compatibility name.

## Important APIs/Data Structures
Primary symbol(s): `index`. Included interfaces: `string.h`, `strings.h`.

## Control Flow
Delegates to `strchr` with the same search semantics, including the terminating NUL character.

## Dependencies
Depends only on interfaces visible from its includes (`string.h`, `strings.h`).

## Integration Points
Integrated as a compatibility shim over neighboring libc primitives, keeping historical BSD/GNU entry points available without duplicating core logic.

## Risks
The main risk is semantic drift from the delegated routine, especially argument order, return value, and whether overlap or empty inputs are supported.

## Test/Build Signals
Smoke tests should compare behavior with the delegated standard routine and cover zero length, empty strings, and boundary values.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/string/index.c` from work item `group_006663`. The source has 38 line(s); extracted symbols: `index`.
