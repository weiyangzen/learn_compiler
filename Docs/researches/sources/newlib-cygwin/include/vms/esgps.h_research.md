# Research: sources/newlib-cygwin/include/vms/esgps.h

## Purpose
Defines Alpha VMS Extended Shared Program Section Definition entries.

## Important APIs/Data Structures
`struct vms_esgps` stores entry type, size, alignment, flags, allocation length, image base offset, symbol-vector offset/value, and counted name. `ESGPS__V_*` flags mirror the EGPS psect flags.

## Control Flow
EGSD parsers dispatch shared psect definitions here, decode flags and base/value fields, then create or bind shareable-image section metadata.

## Dependencies
Standalone header, semantically paired with `egps.h`.

## Integration Points
Used by BFD VMS handling for shareable image psects and symbol-vector-aware section definitions.

## Risks
The duplicate flag set must stay synchronized with EGPS. Base and value fields mix 32-bit and 64-bit external widths, so conversion must be precise.

## Test/Build Signals
Tests should compare EGPS/ESGPS flag behavior, shared psect base offsets, vector offsets, and alignment handling.
