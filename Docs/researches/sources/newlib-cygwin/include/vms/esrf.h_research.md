# Research: sources/newlib-cygwin/include/vms/esrf.h

## Purpose
Defines Alpha VMS Extended GSD Global Symbol Reference entries.

## Important APIs/Data Structures
`struct vms_esrf` embeds `vms_egsy` and adds counted symbol name storage. `ESRF__B_NAMLNG` provides the name-length offset.

## Control Flow
EGSD parsers dispatch symbol-reference entries here, decode common symbol metadata, and create unresolved or imported symbol references.

## Dependencies
Requires `vms_egsy` definition from `egsy.h` before inclusion.

## Integration Points
Used by VMS object readers to populate undefined/reference symbols for linker resolution.

## Risks
Include order matters. The fixed 31-byte name field may not cover extended long-symbol schemes.

## Test/Build Signals
Tests should cover weak references, normal references, name-length limits, and unresolved-symbol resolution.
