# Research: sources/newlib-cygwin/include/vms/egsy.h

## Purpose
Defines the common Alpha VMS Extended Global Symbol entry prefix and symbol flag bits.

## Important APIs/Data Structures
`struct vms_egsy` stores entry type, size, data type, padding, and flags. Macros define weak, definition, reserved, relocatable, conditional, vectored, normal procedure, and quad-value flags.

## Control Flow
Entry-specific symbol records embed or repeat this layout. Parsers decode `flags` to decide definition/reference state, relocation behavior, and value size.

## Dependencies
Standalone common-symbol header.

## Integration Points
Included conceptually by ESDF, ESRF, EGST, and other VMS symbol entry formats.

## Risks
Flags are stored as byte arrays in records and must be endian-converted before bit tests. The offset macro `EGSY__W_FLAGS` is a binary layout contract.

## Test/Build Signals
Tests should cover weak definitions, undefined references, quad values, and flag-offset assumptions in packed binary fixtures.
