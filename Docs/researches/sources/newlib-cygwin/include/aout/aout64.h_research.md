# Research: sources/newlib-cygwin/include/aout/aout64.h

## Purpose
This header provides generic a.out object-file definitions with support for wider word sizes and 64-bit relocation variants. It is a core format description used by BFD-style consumers to compute section addresses, file offsets, symbol records, and relocation records.

## Important APIs/Data Structures
Important data structures are `struct external_exec`, `struct external_nlist`, `struct internal_nlist`, `struct reloc_std_external`, `struct reloc_std_internal`, `struct reloc_ext_external`, and `struct reloc_internal`. Key macros include `BYTES_IN_WORD`, `EXEC_BYTES_SIZE`, magic constants `OMAGIC`, `NMAGIC`, `ZMAGIC`, `BMAGIC`, `QMAGIC`, `N_BADMAG`, `N_IS_QMAGIC`, `N_SEGSIZE`, `N_HEADER_IN_TEXT`, `N_SHARED_LIB`, `N_TXTADDR`, `N_TXTOFF`, `N_TXTSIZE`, `N_DATADDR`, `N_BSSADDR`, and the offset macros for data, relocations, symbols, and strings. `enum reloc_type` includes classic relocations plus 64-bit and SPARC v9-oriented entries.

## Control Flow
The header is entirely macro-driven. It selects magic constants based on `ARCH_SIZE`, defines defaults only when target-specific headers have not already supplied overrides, and computes addresses and offsets from magic type, entry point, page size, segment size, and section lengths.

## Dependencies
It depends on BFD integer types `bfd_byte` and `bfd_vma`, and on target macros such as `ARCH_SIZE`, `TARGET_PAGE_SIZE`, `SEGMENT_SIZE`, and `TEXT_START_ADDR`. Some behavior is intentionally designed to be overridden by target-specific headers.

## Integration Points
This file is the generic layer for a.out back ends. Platform headers such as Sun, HP, Dynix, Adobe, or encapsulated COFF variants override pieces of the macro set while retaining the common symbol and relocation model.

## Risks
The address and size formulas encode historical a.out conventions and heuristics, especially for `ZMAGIC`, `QMAGIC`, and whether the exec header is part of text. Incorrect target overrides can shift every section offset. There are unresolved comments around 64-bit string table and archive-index representation, indicating format uncertainty.

## Test/Build Signals
Relevant tests parse known OMAGIC, NMAGIC, ZMAGIC, and QMAGIC files and compare computed text/data/bss addresses and file offsets against expected values. Build failures usually surface as missing target macros or duplicate structure definitions when include ordering is wrong.
