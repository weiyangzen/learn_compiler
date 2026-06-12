# Research: sources/newlib-cygwin/include/vms/prt.h

## Purpose
Defines Alpha VMS image section protection code constants.

## Important APIs/Data Structures
`PRT__C_*` constants map protection codes 0-15 to combinations of no access, kernel, executive, supervisor, and user read/write permissions.

## Control Flow
No functions are present. Consumers decode or emit protection code values when reading descriptors or change-protection records.

## Dependencies
Standalone constants header.

## Integration Points
Used with `vms/eicp.h` and image section handling to describe runtime memory access permissions.

## Risks
These are numeric ABI constants. Misinterpreting privilege levels can produce incorrect security or loader behavior.

## Test/Build Signals
Tests should map all 16 values to expected permission descriptions and verify invalid values are rejected by callers.
