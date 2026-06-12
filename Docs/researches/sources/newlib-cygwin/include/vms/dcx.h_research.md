# Research: sources/newlib-cygwin/include/vms/dcx.h

## Purpose
Defines Alpha VMS external decompression map records used by BFD when handling compressed VMS library or object data.

## Important APIs/Data Structures
`struct vms_dcxmap` contains map size, version, sanity value, flags, and submap counters. `struct vms_dcxsbm` describes a submap with character range, escape byte, flags, node count, and next pointer.

## Control Flow
Readers decode the DCX map header, then follow submap records to configure decompression tables. No functions are declared here.

## Dependencies
Standalone external-format header.

## Integration Points
Used with VMS library headers that point to DCX map blocks, especially `vms/lbr.h` via `dcxmapvbn`.

## Risks
Fields are byte arrays and must be decoded with VMS endian rules. Malformed counts or next links can cause decompressor overrun unless validated.

## Test/Build Signals
Tests should parse known DCX maps, validate sanity/version checks, and reject malformed submap chains.
