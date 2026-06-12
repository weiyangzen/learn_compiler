# Research: sources/newlib-cygwin/include/coff/mips.h

## Purpose
`coff/mips.h` defines MIPS ECOFF file, optional-header, relocation, and external debug-record layouts. It adapts generic COFF records while adding MIPS-specific packed relocation and symbol/debug encodings.

## Important APIs/Data Structures
Important definitions include `MIPS_ECOFF_BADMAG`, MIPS `AOUTHDR`, `external_reloc`, relocation bit masks, `MIPS_R_*` relocation constants, `MIPS_IS_STAB` helpers, and external debug structures such as `hdr_ext`, `fdr_ext`, `pdr_ext`, `rpdr_ext`, `line_ext`, `sym_ext`, `ext_ext`, `dnr_ext`, `rfd_ext`, and `opt_ext`.

## Control Flow
The header suppresses generic optional headers, includes `coff/external.h`, validates ECOFF magic values from `coff/ecoff.h`, and reads 8-byte packed MIPS relocations. Debug readers decode packed fields with endian-specific masks and shifts before constructing internal ECOFF symbol records.

## Dependencies
It depends on `coff/external.h` and on MIPS/ECOFF constants from `coff/ecoff.h`, especially magic numbers and STABS helpers. It also relies on BFD endian-aware swap code for packed bitfields.

## Integration Points
MIPS ECOFF BFD backends use this header for object recognition, relocation application, debug information loading, and symbol/line mapping. It links the common ECOFF debug model with MIPS external record widths.

## Risks
Relocation and debug records are densely packed and endian-dependent. `MIPS_R_REFHI`/`MIPS_R_REFLO` and related pair behavior require backend coordination. Reusing generic COFF relocation size or optional-header size would misparse MIPS ECOFF.

## Test/Build Signals
Tests should parse big- and little-endian MIPS ECOFF objects, validate `RELSZ == 8`, cover high/low and GP-relative relocations, decode FDR/SYMR packed fields, and verify STABS mark/unmark handling.
