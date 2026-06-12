# Research: sources/newlib-cygwin/include/vms/eobjrec.h

## Purpose
Defines Alpha VMS Extended Object Record top-level record type IDs and common record prefix.

## Important APIs/Data Structures
`struct vms_eobjrec` stores record type and size. Constants identify EMH, EEOM, EGSD, ETIR, EDBG, and ETBT record types plus the maximum assigned type.

## Control Flow
Object parsers read the common prefix, switch on `EOBJ__C_*`, and dispatch the remaining record bytes to the matching specialized header parser.

## Dependencies
Standalone header, usually included with `emh.h`, `egsd.h`, `etir.h`, and `eeom.h`.

## Integration Points
This is the first-level dispatch contract for VMS extended object modules in BFD.

## Risks
Several comments contain spelling mistakes, but constants are the meaningful ABI. The disabled subtype field indicates older or alternate layouts must not be assumed.

## Test/Build Signals
Tests should cover dispatch for all defined record types, maximum type handling, and short record rejection.
