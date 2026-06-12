# Research: sources/newlib-cygwin/include/elf/aarch64.h

## Purpose
`elf/aarch64.h` defines AArch64 ELF processor extensions for BFD, especially relocation numbers for both ILP32-style `P32` ABI objects and normal 64-bit AArch64 objects.

## Important APIs/Data Structures
The header defines `PT_AARCH64_ARCHEXT`, `SHT_AARCH64_ATTRIBUTES`, `SHF_ENTRYSECT`, and `SHF_COMDEF`. Its main API is `START_RELOC_NUMBERS(elf_aarch64_reloc_type)` with many `R_AARCH64_*` constants covering absolute/prel data relocations, MOVW groups, ADR/ADRP page relocations, LD/ST low-12 relocations, branch relocations, GOT, TLS GD/IE/LE/TLSDESC, dynamic relocations, and `IRELATIVE`.

## Control Flow
There is no runtime code. `elf/reloc-macros.h` expands the relocation list into an enum for consumers, and linker/relocation code switches on the generated values.

## Dependencies
It depends on generic ELF constants such as `PT_LOPROC` and on `elf/reloc-macros.h` for enum generation.

## Integration Points
The constants are consumed by AArch64 assembler, BFD relocation howtos, dynamic linker relocation emission, TLS relaxation code, and attribute-section handling.

## Risks
The file interleaves P32 and 64-bit relocation namespaces with different numeric ranges; using the wrong ABI relocation set will create incompatible objects. Page-relative relocations and `_NC` variants encode overflow-check policy in the relocation name, so relaxation code must preserve those semantics.

## Test/Build Signals
Useful signals include AArch64 and AArch64-P32 target builds, relocation-number enum checks, assembler/linker fixtures for GOT/TLS/TLSDESC/dynamic relocations, and attribute-section round trips.
