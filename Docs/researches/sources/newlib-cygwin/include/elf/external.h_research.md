# Research: sources/newlib-cygwin/include/elf/external.h

## Purpose
Defines BFD ELF on-disk, byte-oriented structures for generic ELF files, including 32-bit and 64-bit headers, program headers, section headers, symbols, relocations, dynamic entries, versioning records, hash buckets, move records, syminfo, and section-group entries.

## Important APIs/Data Structures
Important structures include `Elf32_External_Ehdr`, `Elf64_External_Ehdr`, `Elf32_External_Phdr`, `Elf64_External_Phdr`, `Elf32_External_Shdr`, `Elf64_External_Shdr`, external symbol, relocation, dynamic, GNU version, hash, move, syminfo, and group-entry layouts. Every scalar field is stored as `unsigned char` arrays so BFD can swap endianness and word size explicitly.

## Control Flow
There is no executable control flow. The operational path is data conversion: readers fill these external layouts from object bytes, BFD swap routines decode them into internal forms, and writers encode internal forms back into these byte arrays.

## Dependencies
The header expects the common ELF constants from the surrounding BFD ELF include stack. It deliberately avoids target-specific relocation headers and provides neutral structures shared by all architectures.

## Integration Points
Used by BFD and binutils readers/writers at the boundary between file contents and in-memory `Elf_Internal_*` records. Architecture headers provide the relocation numbers and processor flags that populate fields declared here, especially `e_machine`, `e_flags`, `sh_type`, `sh_flags`, `r_info`, and dynamic tags.

## Risks
The key risk is treating byte arrays as host integers or assuming native alignment. External layouts also differ between 32-bit and 64-bit ELF, so consumers must select the correct structure before swapping.

## Test/Build Signals
Build signals are compile-time ABI consistency and successful object parsing. Practical checks include building BFD/binutils and using tools such as readelf/objdump on 32-bit and 64-bit objects to verify header, symbol, relocation, dynamic, and version sections decode correctly.
