# Research: sources/newlib-cygwin/include/vms/egsd.h

## Purpose
Defines Alpha VMS Extended Global Symbol Directory record framing and entry type identifiers.

## Important APIs/Data Structures
`vms_egsd` is the record header with type, size, and alignment padding. `vms_egsd_entry` is the common per-entry prefix. `EGSD__C_*` constants identify psect, symbol, ident-check, shareable psect, vectored, masked, and GST symbol entries.

## Control Flow
Parsers read an EGSD record, start at `EGSD__K_ENTRIES`, then iterate entries using each `gsdsiz` and dispatch on `gsdtyp`.

## Dependencies
Standalone dispatch header used with entry-specific headers such as `egps.h`, `egsy.h`, `esdf.h`, and `esrf.h`.

## Integration Points
Central to VMS object symbol and psect parsing in BFD.

## Risks
Incorrect entry-size advancement can desynchronize the whole record. Entry type constants must match entry-specific structure assumptions.

## Test/Build Signals
Tests should parse mixed EGSD records, zero/short entry sizes, unknown entry types, and maximum record-boundary conditions.
