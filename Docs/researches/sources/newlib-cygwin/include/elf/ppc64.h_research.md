# Research: sources/newlib-cygwin/include/elf/ppc64.h

## Purpose
Defines 64-bit PowerPC ELF relocation numbers, TLS relocation classification, and PowerPC64 dynamic tags.

## Important APIs/Data Structures
Exports `elf_ppc64_reloc_type`, including high/low adjusted address pieces, branch and PLT forms, TOC and GOT forms, dynamic relocations, TLS relocations, and newer high-part forms. `IS_PPC64_TLS_RELOC(R)` classifies TLS relocations. Dynamic tags include `DT_PPC64_GLINK`, `DT_PPC64_OPD`, `DT_PPC64_OPDSZ`, and `DT_PPC64_TLSOPT`.

## Control Flow
No runtime implementation is present. TLS identification is handled through a macro range test.

## Dependencies
Includes `elf/reloc-macros.h` and common ELF dynamic tag constants.

## Integration Points
PPC64 BFD relocation handling, function descriptor/OPD processing, glink handling, TLS optimization, dynamic tag parsing, and readelf display consume this header.

## Risks
PPC64 ABI behavior around TOC, OPD, and glink is target-specific. Misclassifying TLS relocations or OPD metadata can break shared libraries and calls through function descriptors.

## Test/Build Signals
Signals include PPC64 target builds, OPD/glink dynamic tag tests, TOC relocation tests, TLS optimization tests, and readelf relocation-name coverage.
