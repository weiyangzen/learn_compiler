# Research: sources/newlib-cygwin/include/vms/esdfv.h

## Purpose
Defines Alpha VMS Extended Symbol Definition entries for vectored symbols.

## Important APIs/Data Structures
`struct vms_esdfv` stores entry type, size, data type, flags, value, psect index, vector index/value, and counted symbol name.

## Control Flow
EGSD parsers dispatch vectored symbol entries here and bind a symbol value to a vector slot or vector metadata.

## Dependencies
Standalone external structure with semantics shared with `egsy.h`.

## Integration Points
Used by VMS shareable image and symbol-vector handling where exported symbols have vector entries.

## Risks
Vector field semantics must match linker symbol-vector layout. Common symbol fields are repeated, increasing the chance of inconsistent handling across symbol variants.

## Test/Build Signals
Tests should cover vectored exports, psect associations, flags, vector-field decoding, and name truncation boundaries.
