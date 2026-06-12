# Research: sources/newlib-cygwin/include/coff/ecoff.h

## Purpose
`coff/ecoff.h` defines common ECOFF constants and external debug-record encodings shared by MIPS and Alpha ECOFF support. It covers magic numbers, section names/types, relocation-section identifiers, STABS marking helpers, packed type/index encodings, and debug swap tables.

## Important APIs/Data Structures
Important constants include `MIPS_MAGIC_*`, `ALPHA_MAGIC*`, `ECOFF_AOUT_OMAGIC`, `ECOFF_AOUT_ZMAGIC`, ECOFF section names, `STYP_*` section flags, `RELOC_SECTION_*` values, and `ECOFF_IS_STAB` helpers. Key structures include `tir_ext`, `rndx_ext`, `aux_ext`, `ecoff_debug_info`, `ecoff_fdrtab_entry`, `ecoff_find_line`, and `ecoff_debug_swap`.

## Control Flow
Format-specific readers validate magic numbers, classify sections, then use the packed external records and bit masks to decode type descriptors, relative indexes, aux entries, and debug tables. Swap functions described by `ecoff_debug_swap` bridge raw ECOFF debug records and internal representations.

## Dependencies
This header assumes BFD scalar types such as `bfd_vma`, `bfd_byte`, and symbolic records from the related ECOFF symbol model. It is directly referenced by architecture headers such as MIPS and Alpha variants.

## Integration Points
BFD ECOFF backends integrate this header with architecture-specific file headers and relocation formats. Debug readers and line mappers use `ecoff_debug_info` and `ecoff_find_line` to expose symbols, procedures, files, strings, and line numbers to higher-level tools.

## Risks
The packed bit layouts have distinct big-endian and little-endian masks. A single wrong shift corrupts symbol classes, type qualifiers, or relative indexes. STABS marking overloads numeric fields, so consumers must consistently mark and unmark codes.

## Test/Build Signals
High-value tests include decoding MIPS and Alpha ECOFF objects of both endian forms, verifying packed field extraction for `tir_ext`, `rndx_ext`, and aux records, reading line tables, and round-tripping debug swap routines without changing symbol counts or string offsets.
