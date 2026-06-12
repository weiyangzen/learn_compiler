# Research: sources/nasm/nasmlib/badenum.c

## Purpose
Formats invalid enum values for debug/display paths without returning NULL.

## Important APIs/Data Structures
Exports `invalid_enum_str(int x)`, backed by a static `char buf[64]`.

## Control Flow
The function writes `"<invalid %d>"` into the static buffer using `snprintf` and returns it.

## Dependencies
Depends on `nasmlib.h` for declarations and standard formatting availability.

## Integration Points
Used by generated perfect-hash enum helpers, especially `<name>_dname`, to provide a printable fallback for out-of-range enum values.

## Risks
The static buffer makes results overwritten on subsequent calls and not thread-safe. Callers must copy the string if they need persistence.

## Test/Build Signals
Simple test should call `invalid_enum_str(123)` and verify the stable textual shape. Generated enum helpers should compile against it.
