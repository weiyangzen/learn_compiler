# Research: sources/newlib-cygwin/include/vms/eidc.h

## Purpose
Defines Alpha VMS Ident Consistency Check records.

## Important APIs/Data Structures
`struct vms_eidc` stores record type, size, flags, and a variable payload containing entity name, object name, and ident string. Flag macros describe binary ident, match-control bit position/mask, and error-severity bit position/mask.

## Control Flow
EGSD or object parsers decode the flags, then parse the variable ASCIC or binary ident payload to enforce or report consistency checks.

## Dependencies
Standalone external record header.

## Integration Points
Used in VMS object linking to compare referenced entity identifiers and determine severity of mismatches.

## Risks
The trailing `name[1]` is a flexible payload pattern and requires record-size bounds checks. Bit masks require shifting from the documented positions.

## Test/Build Signals
Tests should cover ASCII and binary idents, each match policy, each severity, and malformed variable payloads.
