# Research: sources/nasm/output/dwarf.h

## Purpose
Defines DWARF constants used by NASM debug-output implementations, primarily based on DWARF 3 with later DWARF 4/5 additions.

## Important APIs/Data Structures
Provides enums for tags, child flags, forms, attributes, operations, base types, language IDs, calling conventions, line-number opcodes, macro info, and call-frame instructions.

## Control Flow
Header-only declarations; there is no executable control flow. Consumers include the header and use constants while serializing DWARF sections.

## Dependencies
Protected by `OUTPUT_DWARF_H`; no external data dependencies beyond C enum support.

## Integration Points
Used by NASM output/debug modules that emit DWARF records for ELF or other formats.

## Risks
Constants must match the DWARF specification exactly. Missing newer constants can limit debug feature support; wrong values corrupt emitted debug sections.

## Test/Build Signals
Build signal is successful compilation of DWARF emitters. Runtime validation should inspect generated DWARF with `readelf --debug-dump` or similar tools.
