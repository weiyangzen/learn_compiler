# Research: sources/newlib-cygwin/include/elf/arc.h

## Purpose
`elf/arc.h` defines the small ARC ELF machine contract used by BFD for ARC relocation and e_flags interpretation.

## Important APIs/Data Structures
The header declares `elf_arc_reloc_type` with `R_ARC_NONE`, `R_ARC_8`, `R_ARC_16`, `R_ARC_24`, and `R_ARC_32`. It also defines `EF_ARC_MACH`, machine selectors `E_ARC_MACH_ARC5` through `E_ARC_MACH_ARC8`, and `EF_ARC_PIC`.

## Control Flow
There is no runtime flow. Consumers mask `e_flags` with `EF_ARC_MACH` and `EF_ARC_PIC`, then switch on generated relocation enum values.

## Dependencies
It includes `elf/reloc-macros.h` and relies on generic ELF header flag storage.

## Integration Points
The file feeds ARC assembler/linker relocation numbers, BFD machine selection, and PIC-mode compatibility checks.

## Risks
The machine field is only the low nibble of `e_flags`; any unrelated flag manipulation must preserve those bits. The relocation set is sparse and minimal, so target code must not assume generic ELF relocation names exist.

## Test/Build Signals
Good signals include ARC object recognition for each machine flag value, relocation enum checks, and PIC flag preservation through link output.
