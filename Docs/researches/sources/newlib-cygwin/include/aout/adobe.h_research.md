# Research: sources/newlib-cygwin/include/aout/adobe.h

## Purpose
This header defines BFD-facing structures and macros for the Adobe variant of the a.out object format. It describes the on-disk exec header, segment descriptors, symbol table entries, and relocation records for this format.

## Important APIs/Data Structures
`BYTES_IN_WORD` is fixed at 4. `struct external_exec` describes the disk exec header fields as byte arrays. `struct external_segdesc` and `struct internal_segdesc` describe Adobe segment descriptors. `struct external_nlist` and `struct internal_nlist` describe symbol table entries. Relocation structures include `struct reloc_std_external`, `struct reloc_std_internal`, `struct reloc_ext_external`, and `struct reloc_internal`. Constants include Adobe `ZMAGIC` value `0xAD0BE`, symbol types such as `N_UNDF`, `N_TEXT`, `N_DATA`, `N_BSS`, `N_EXT`, set-symbol constants, and `enum reloc_type` values.

## Control Flow
There is no runtime control flow. The preprocessor overrides generic a.out magic and offset macros: Adobe files are accepted only when `a_info` equals `ZMAGIC`, text starts at `N_TXTOFF` value `2048`, and data, relocation, symbol, and string offsets are derived linearly from text size and header fields.

## Dependencies
The structures use `bfd_byte` and `bfd_vma`, so this header depends on BFD type definitions being available before inclusion. It also assumes generic a.out consumers understand macros such as `N_TXTOFF`, `N_DATOFF`, `N_TRELOFF`, `N_DRELOFF`, `N_SYMOFF`, and `N_STROFF`.

## Integration Points
This file plugs into BFD a.out back ends that need to read or write Adobe-format objects. It mirrors many definitions from generic a.out headers but customizes magic numbers, segment descriptors, and file offsets.

## Risks
Several macros are incomplete or explicitly suspicious: `N_TXTADDR`, `N_DATADDR`, and `N_BSSADDR` are left empty, and `N_SEGSIZE` is defined then immediately undefined with a FIXME. Consumers must supply missing behavior or avoid paths that require those macros. The documented text offset apparently differs from observed behavior, so changing `N_TXTOFF` risks breaking compatibility with real files.

## Test/Build Signals
Build signals are successful compilation of the relevant BFD target and correct parsing of known Adobe a.out samples. File-level tests should verify magic rejection, text/data/relocation/symbol/string offsets, and round-tripping of standard and extended relocation entries.
