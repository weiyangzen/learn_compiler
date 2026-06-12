# Research: sources/newlib-cygwin/include/elf/pj.h

## Purpose
Defines picoJava ELF relocation numbers and `e_flags` bits for architecture and calling convention variants.

## Important APIs/Data Structures
Exports `elf_pj_reloc_type`, including data direct 32-bit, code relative 32/16-bit, code direct 32/16-bit, code low/high 16-bit relocations, and GNU vtable markers. It also defines `EF_PICOJAVA_ARCH`, `EF_PICOJAVA_NEWCALLS`, and `EF_PICOJAVA_GNUCALLS`.

## Control Flow
No runtime control flow exists.

## Dependencies
Includes `elf/reloc-macros.h`.

## Integration Points
picoJava assembler/linker relocation handling, code/data address treatment, calling-convention compatibility checks, and readelf display use this header.

## Risks
The code/data relocation distinction matters for address-space interpretation. Nonstandard GNU calling convention flags must be checked before linking incompatible objects.

## Test/Build Signals
Signals include picoJava target builds, code/data relocation tests, call-convention flag compatibility tests, and readelf decoding.
