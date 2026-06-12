# Research: sources/newlib-cygwin/include/elf/mips.h

## Purpose
Defines the large MIPS ELF ABI surface for BFD: relocation numbers, architecture and ABI flags, processor-specific sections, dynamic tags, symbol attributes, MIPS64 relocation encodings, option records, register-info records, and helper prototypes.

## Important APIs/Data Structures
Exports `elf_mips_reloc_type` with classic, branch, GOT, GP-relative, literal, call, 64-bit, TLS, microMIPS/MIPS16, and extension relocations. `e_flags` definitions cover noreorder, PIC/CPIC, XGOT, ABI2, 32-bit mode, FP64, NaN2008, ASE flags, architecture levels, ABI values, and many machine subtypes. The file defines MIPS-specific section indices, section types, section flags, program headers, dynamic tags, run-time flags, and symbol `st_other` helpers for PLT, PIC, MIPS16, microMIPS, compressed, and optional symbols. Structs include `Elf32_Lib`, conflict/gptab records, `Elf32_RegInfo`, MIPS64 external/internal Rel/Rela records, options records, `Elf64_*_RegInfo`, and msym records. It declares BFD swap helpers for reginfo and options.

## Control Flow
No runtime functions are implemented here, but macro helpers perform bit extraction and setting for relocation and symbol metadata. The header defines both external byte-array records and internal host-side records.

## Dependencies
Includes `elf/reloc-macros.h` and relies on BFD types and common ELF constants. Declared swap functions are implemented elsewhere in BFD.

## Integration Points
MIPS is deeply integrated with BFD object reading/writing, dynamic linker metadata, linker GOT layout, ABI compatibility checks, register-info swapping, options sections, MIPS16/microMIPS mode handling, and readelf display.

## Risks
The ABI surface is sparse and historically layered. A visible typo-like macro `ELF32_MS_FLAGS(i)     (i) & 0xff)` has a mismatched parenthesis in this header and would be hazardous if used as-is. MIPS64 packs multiple relocation types and special symbols into `r_info`, so generic ELF relocation decoding is insufficient.

## Test/Build Signals
Signals include MIPS BFD builds, relocation decoding for 32/64-bit objects, ABI and architecture flag merge tests, GOT/dynamic tag tests, options/reginfo swapping tests, MIPS16 and microMIPS symbol tests, and TLS relocation coverage.
