# Research: sources/newlib-cygwin/include/som/reloc.h

## Purpose
Defines numeric SOM relocation and fixup request codes for BFD SOM relocation parsing and emission.

## Important APIs/Data Structures
The header is a collection of `R_*` constants including no-relocation, data/code symbol relocations, calls, DP-relative, PLT/DLT, statement/debug markers, selector modes, compensation records, and reserved markers.

## Control Flow
No executable flow exists. Consumers switch on relocation code values and apply backend-specific relocation handling or metadata interpretation.

## Dependencies
No includes or external symbols.

## Integration Points
Used by SOM BFD relocation readers, writers, and disassemblers to classify fixup records.

## Risks
Numeric values are file-format ABI. Renumbering or reusing constants would corrupt relocation interpretation. Some codes represent debug/control records rather than address relocations.

## Test/Build Signals
Relocation fixture tests should cover every supported code class, unknown/reserved values, and round-trip preservation of debug/control records.
