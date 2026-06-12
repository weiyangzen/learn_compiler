# Research: sources/newlib-cygwin/include/coff/mcore.h

## Purpose
`coff/mcore.h` defines Motorola MCore COFF/PE ABI details. It provides machine magic, PE defaults, MCore relocation type constants, and a 14-byte relocation record layout.

## Important APIs/Data Structures
Important definitions include `_COFF_MORE_H`, `MCOREMAGIC`, `MCOREBADMAG`, `IMAGE_REL_MCORE_*` relocation constants, `PEMCORE`, `IMAGE_NT_OPTIONAL_HDR_MAGIC`, NT alignment/default stack macros, and `external_reloc` with `r_vaddr`, `r_symndx`, `r_type`, and `r_offset`.

## Control Flow
The header configures generic COFF for COMDAT aux entries and 2-byte line numbers, then defines MCore-specific magic and relocation constants. Readers validate `MCOREMAGIC` and consume 14-byte relocation entries that include an explicit offset field.

## Dependencies
It includes `coff/external.h`. PE integration relies on shared PE/COFF expectations for optional-header magic and NT default layout values.

## Integration Points
BFD MCore backends, assemblers, and linkers use these definitions when emitting PE-like MCore objects, interpreting PC-relative immediate relocations, JSR relocations, absolute addresses, and RVA relocations.

## Risks
The header guard name and closing comment differ (`_COFF_MORE_H` vs `__COFF_MCORE_H`), which is harmless but can confuse maintenance. Generic 10-byte COFF relocation assumptions are wrong for MCore. Some magic/default comments indicate invented or borrowed values, so compatibility testing matters.

## Test/Build Signals
Tests should parse MCore objects, verify `RELSZ == 14`, exercise every `IMAGE_REL_MCORE_*` relocation, and inspect PE optional-header defaults and COMDAT aux records.
