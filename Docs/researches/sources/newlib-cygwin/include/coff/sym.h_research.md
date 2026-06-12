# Research: sources/newlib-cygwin/include/coff/sym.h

## Purpose
`coff/sym.h` declares the internal Third Eye/MIPS ECOFF symbolic debug table format. It models headers, file descriptors, procedure descriptors, symbols, externals, type information, relative indexes, dense numbers, aux entries, optimization records, and file-index tables.

## Important APIs/Data Structures
Important structures and typedefs include `HDRR`, `FDR`, `PDR`, `RPDR`, `LINER`, `SYMR`, `EXTR`, `TIR`, `RNDXR`, `DNR`, `AUXU`, `OPTR`, `RFDT`, and `FIT`, along with pointer aliases and byte-size macros such as `cbHDRR`, `cbFDR`, `cbPDR`, and `cbSYMR`. Sentinel macros such as `ifdNil`, `isymNil`, `issNil`, and `indexNil` define invalid indexes.

## Control Flow
Debug consumers start from `HDRR`, whose counts and offsets locate each table. File descriptors point into symbol, line, procedure, aux, string, and relative-file tables. Procedure descriptors map address ranges to line and register metadata; symbols use type and storage fields defined with `symconst.h`.

## Dependencies
The header uses `bfd_vma` for offsets and addresses and relies on the constant vocabulary from `coff/symconst.h` for languages, storage classes, symbol types, base types, and type qualifiers.

## Integration Points
MIPS and ECOFF debug readers use these structures after external records are swapped into host-endian internal form. Assemblers, linkers, debuggers, and symbol dump tools can navigate ECOFF debug sections through this shared model.

## Risks
The table format is index-heavy; one corrupt count or base offset can cascade through many arrays. Some constants are repeated near the end for non-C consumers and include unusual syntax such as `16#fffff`, so C inclusion paths must avoid interpreting incompatible fragments incorrectly. `long` sizing assumptions are an integration risk.

## Test/Build Signals
Tests should parse ECOFF debug tables with multiple files and procedures, verify every `cb*` size expectation, resolve local and external symbols, map addresses to line records, and handle nil indexes without out-of-bounds table access.
