# Research: sources/newlib-cygwin/include/vms/emh.h

## Purpose
Defines Alpha VMS Extended Module Header record types and fixed header layouts for extended object modules.

## Important APIs/Data Structures
`vms_emh_common` stores record type, size, and subtype. `vms_emh_mhd` adds structure level, architecture fields, maximum record size, and trailing ASCIC module metadata. `vms_emh_lnm` frames language processor name records. Macros define EMH subtypes and EOBJ object constraints.

## Control Flow
Object readers start with EMH records, dispatch by subtype, establish module metadata and object limits, then continue to EGSD/ETIR/EEOM records.

## Dependencies
Standalone external-format header.

## Integration Points
Used at the beginning of VMS extended object parsing and linked with `eobjrec.h` record type IDs.

## Risks
Trailing variable ASCIC fields are not represented in fixed structs. EOBJ limits should be validated before trusting later record sizes or symbol lengths.

## Test/Build Signals
Tests should parse module headers, language-name records, invalid structure levels, excessive record sizes, and variable metadata strings.
