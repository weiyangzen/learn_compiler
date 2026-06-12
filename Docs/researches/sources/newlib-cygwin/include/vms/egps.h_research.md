# Research: sources/newlib-cygwin/include/vms/egps.h

## Purpose
Defines Alpha VMS Extended Program Section Definition records.

## Important APIs/Data Structures
`struct vms_egps` stores entry type, size, alignment, flags, allocation length, and a counted section name. Flag macros describe PIC, library, overlay, relocatable, global, shareable, executable, readable, writable, vector, demand-zero, common, and 64-bit allocation attributes.

## Control Flow
EGSD entry parsers dispatch to this layout for psect definitions, decode flags, and register section allocation/name metadata.

## Dependencies
Standalone but normally consumed after `vms/egsd.h` entry dispatch.

## Integration Points
Used by VMS object readers to create BFD sections from object psects.

## Risks
Name length is limited to the fixed 31-byte storage. Flags overlap semantically with `esgps.h`, so shared handling should stay synchronized.

## Test/Build Signals
Object fixtures should validate alignment, flag decoding, allocation size, and name-length boundary behavior.
