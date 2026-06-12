# Research: sources/newlib-cygwin/include/coff/mipspe.h

## Purpose
`coff/mipspe.h` defines MIPS Windows CE PE/COFF target details, particularly for little-endian MIPS VR4111-style objects.

## Important APIs/Data Structures
Important constants include `MIPS_ARCH_MAGIC_WINCE`, `MIPS_PE_MAGIC`, `MIPSBADMAG`, NT alignment/default stack macros, `MIPS_R_ABSOLUTE`, `MIPS_R_REFHALF`, `MIPS_R_REFWORD`, `MIPS_R_JMPADDR`, `MIPS_R_REFHI`, `MIPS_R_REFLO`, `MIPS_R_GPREL`, `MIPS_R_LITERAL`, `MIPS_R_SECTION`, `MIPS_R_SECREL`, `MIPS_R_SECRELLO`, `MIPS_R_SECRELHI`, `MIPS_R_RVA`, and `MIPS_R_PAIR`. The relocation record is the standard 10-byte COFF form.

## Control Flow
The header configures generic COFF for 2-byte line numbers and COMDAT aux fields, validates the Windows CE MIPS magic, and lets PE/COFF backends interpret 10-byte relocation records using MIPS PE relocation constants.

## Dependencies
It includes `coff/external.h` and coordinates with PE optional-header defaults used by Windows CE targets.

## Integration Points
MIPS PE BFD support, assemblers, and linkers use this header when producing Windows CE objects and images. Relocation constants bridge MIPS instruction relocations with PE-specific section, RVA, and section-relative relocation kinds.

## Risks
The comment about the offset field is inherited from H8 text but the actual structure has no offset field, so maintainers should trust the structure and `RELSZ`. `MIPS_R_PAIR` uses `symndx` as a signed 16-bit addend, which differs from normal symbol-index interpretation.

## Test/Build Signals
Tests should recognize Windows CE MIPS magic, verify 10-byte relocation parsing, exercise `REFHI`/`PAIR`, `SECRELHI`/`PAIR`, RVA, and section-relative relocations, and inspect NT alignment defaults in emitted images.
