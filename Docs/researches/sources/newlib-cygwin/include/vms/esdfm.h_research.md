# Research: sources/newlib-cygwin/include/vms/esdfm.h

## Purpose
Defines Alpha VMS Extended Symbol Definition entries carrying version masks.

## Important APIs/Data Structures
`struct vms_esdfm` stores entry type, size, data type, flags, value, psect index, version mask, and counted name.

## Control Flow
EGSD parsers use this layout for masked symbol definitions, decode the version mask, and apply symbol visibility/version matching rules.

## Dependencies
Standalone structure but semantically shares flag meanings with `egsy.h`.

## Integration Points
Used by VMS symbol handling for versioned or masked symbol definitions in shareable images or libraries.

## Risks
The structure duplicates common symbol fields instead of embedding `vms_egsy`, so drift from common symbol semantics is possible. Version mask endianness must be handled explicitly.

## Test/Build Signals
Tests should cover version-mask matching, symbol flags, psect index decoding, and malformed size/name fields.
