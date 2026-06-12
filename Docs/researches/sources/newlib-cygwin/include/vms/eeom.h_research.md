# Research: sources/newlib-cygwin/include/vms/eeom.h

## Purpose
Defines the Alpha VMS Extended End Of Module record.

## Important APIs/Data Structures
`struct vms_eeom` contains record type/size, conditional linkage-pair count, completion code, transfer-address flags, psect index, and transfer address. Constants define success, warning, error, abort, and weak-transfer flag values.

## Control Flow
Object readers encounter this record at module termination, validate completion status, and optionally capture the transfer address.

## Dependencies
Standalone external record header.

## Integration Points
Used by VMS object parsers after EMH/EGSD/ETIR records to finalize module state.

## Risks
Completion status affects whether an object should be accepted. Transfer address interpretation depends on psect index and weak flag.

## Test/Build Signals
Tests should cover all completion codes, weak transfer addresses, missing transfer address cases, and record-size validation.
