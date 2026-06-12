# Research: sources/newlib-cygwin/include/elf/sparc.h

## Purpose
Defines SPARC ELF flags, ordered section semantics, register symbol type, relocation numbers, SPARC64 relocation type-data helpers, dynamic tag, GNU object attributes, and hardware capability bits.

## Important APIs/Data Structures
Exports `EF_SPARC_32PLUS*`, vendor extension flags, endian flag, SPARCV9 memory model flags, `SHN_BEFORE`, `SHN_AFTER`, `SHF_ORDERED`, and `STT_REGISTER`. The `elf_sparc_reloc_type` enum includes classic SPARC relocations, register relocations, GOT/PLT/dynamic, unaligned and high/low forms, TLS relocations, and GNU vtable markers. It also defines `ELF64_R_TYPE_DATA`, `ELF64_R_TYPE_ID`, `ELF64_R_TYPE_INFO`, `DT_SPARC_REGISTER`, `Tag_GNU_Sparc_HWCAPS`, and many `ELF_SPARC_HWCAP_*` feature bits.

## Control Flow
No runtime code exists. Relocation type-data helpers are macros that pack and unpack SPARC64 relocation metadata.

## Dependencies
Includes `elf/reloc-macros.h` and assumes BFD integer types plus common ELF constants.

## Integration Points
SPARC BFD relocation handling, SPARCV9 memory model checks, register-symbol dynamic tags, hardware capability attributes, TLS handling, and readelf decoding use this file.

## Risks
SPARC64 stores extra data in relocation type bits; generic type extraction loses information. Ordered section indices and register symbols require linker support beyond ordinary ELF semantics.

## Test/Build Signals
Signals include SPARC target builds, SPARC64 relocation type-data tests, hardware capability attribute parsing, register-symbol dynamic tag tests, TLS tests, and ordered-section tests.
