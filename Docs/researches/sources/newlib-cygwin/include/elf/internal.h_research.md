# Research: sources/newlib-cygwin/include/elf/internal.h

## Purpose
Defines BFD ELF in-memory structures and helper macros used after external ELF records have been byte-swapped and normalized for host processing.

## Important APIs/Data Structures
Important structures include `Elf_Internal_Ehdr`, `Elf_Internal_Phdr`, `Elf_Internal_Shdr`, `Elf_Internal_Sym`, `Elf_Internal_Note`, `Elf_Internal_Rela`, `Elf_Internal_Dyn`, version definition/need records, `Elf_Internal_Syminfo`, `elf_internal_group`, and `elf_segment_map`. Segment-membership macros include `ELF_TBSS_SPECIAL`, `ELF_SECTION_SIZE`, `ELF_SECTION_IN_SEGMENT`, and `ELF_SECTION_IN_SEGMENT_STRICT`.

## Control Flow
There are no functions, but the segment-membership macros encode important linker control flow: they test allocation, TLS/TBSS special cases, file offsets, VMAs, LMAs, segment sizes, and strictness rules to decide whether a section belongs in a program segment.

## Dependencies
Depends on BFD core types such as `bfd`, `bfd_vma`, `bfd_size_type`, `file_ptr`, and `asection`, plus common ELF constants supplied by the include stack.

## Integration Points
This is the central format passed among BFD ELF back ends, linkers, and readers after decoding `external.h` structures. Target headers add machine-specific constants that are stored in these generic internal fields.

## Risks
The internal reserved section indices intentionally use unsigned negative values, unlike external 16-bit encodings. Segment inclusion macros are sensitive to off-by-one boundaries and TLS/NOBITS behavior, which can affect loader-visible program headers.

## Test/Build Signals
Build signals include successful compilation of all ELF BFD back ends. Runtime validation should compare readelf/objdump output and linker-produced program headers for sections near segment boundaries, NOBITS/TBSS sections, and extended section-index cases.
