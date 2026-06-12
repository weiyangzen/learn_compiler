# Research: sources/newlib-cygwin/include/vms/dmt.h

## Purpose
Defines Alpha VMS Debug Module Table external records.

## Important APIs/Data Structures
`vms_dmt_header` stores a module's DST offset, chunk size, psect count, and padding. `vms_dmt_psect` stores each psect's start address and length.

## Control Flow
Readers use the header to locate a module's debug symbol table chunk, then read the listed psect address ranges. No functions are implemented.

## Dependencies
Standalone VMS external-format header.

## Integration Points
Used with `vms/dst.h` and image symbol/debug headers to map debug records back to module psects.

## Risks
All numeric fields are external byte arrays. Incorrect psect count or size validation can desynchronize debug parsing.

## Test/Build Signals
Fixture tests should validate module offset/size decoding and psect range extraction from debug-enabled VMS images.
