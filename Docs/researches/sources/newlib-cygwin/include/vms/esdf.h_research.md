# Research: sources/newlib-cygwin/include/vms/esdf.h

## Purpose
Defines Alpha VMS Extended GSD Global Symbol Definition entries.

## Important APIs/Data Structures
`struct vms_esdf` embeds `vms_egsy`, then adds symbol value, code address, code-address psect index, definition psect index, and counted symbol name. `ESDF__B_NAMLNG` provides the name-length field offset.

## Control Flow
EGSD parsers dispatch symbol-definition entries here, decode the common symbol header, then register value/code-address and psect binding.

## Dependencies
Requires `struct vms_egsy` from `egsy.h` to be visible first.

## Integration Points
Used by VMS object symbol readers to create definitions in BFD symbol tables.

## Risks
Header include order matters. Name is fixed at 31 bytes plus length field, so long names need alternate handling if supported elsewhere.

## Test/Build Signals
Tests should cover defined/weak/relocatable symbols, code address fields, psect indexes, and name-length boundaries.
