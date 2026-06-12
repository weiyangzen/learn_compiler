# Research: sources/newlib-cygwin/include/coff/alpha.h

## Purpose
`coff/alpha.h` defines Alpha ECOFF external file, optional, section, relocation, and symbolic debug record layouts. It is an Alpha-specific companion to `coff/ecoff.h`.

## Important APIs/Data Structures
Key structures include `external_filehdr`, `external_aouthdr`, `external_scnhdr`, `external_reloc`, and Alpha-width ECOFF debug records such as `hdr_ext`, `fdr_ext`, and `pdr_ext`. Important constants include `ALPHA_ECOFF_BADMAG`, `ALPHA_ECOFF_COMPRESSEDMAG`, `F_ALPHA_OBJECT_TYPE_MASK`, `F_ALPHA_NO_SHARED`, `F_ALPHA_SHARABLE`, `F_ALPHA_CALL_SHARED`, `AOUTSZ`, `SCNHSZ`, `RELSZ`, and `ALPHA_R_*` relocation types.

## Control Flow
Consumers include `coff/ecoff.h` first for magic numbers and common ECOFF symbols, validate Alpha file magic and flags, read 64-bit-heavy headers and sections, then decode relocations from the packed `r_bits` field. ECOFF debug readers use Alpha-specific external record widths before swapping into internal debug structures.

## Dependencies
The file explicitly depends on `coff/ecoff.h` being included before it. It also relies on BFD byte-swapping code for the unsigned-byte external records and on ECOFF debug constants.

## Integration Points
This header feeds Alpha ECOFF BFD backends, object dumpers, linkers, and debuggers. Its relocation constants map Alpha instruction/addressing forms such as GP-relative, branch, literal use, operation-stack, and immediate relocations.

## Risks
The relocation bit masks assume Alpha ECOFF is little-endian. `ALPHA_R_LITERALSLEAZY` overloads an existing relocation value used by BSD variants. Mixed 4-byte and 8-byte fields make truncation bugs likely if consumers use generic COFF assumptions.

## Test/Build Signals
Tests should parse Alpha ECOFF files with normal, BSD, and compressed magic handling, verify 64-bit file offsets and section addresses, decode all packed relocation fields, and cover representative `ALPHA_R_LITERAL`, `ALPHA_R_LITUSE`, GP-relative, and branch relocations.
