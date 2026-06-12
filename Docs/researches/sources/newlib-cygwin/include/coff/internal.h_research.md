# Research: sources/newlib-cygwin/include/coff/internal.h

## Purpose
`coff/internal.h` defines BFD's host-side internal representation for COFF and PE/COFF metadata. It centralizes file headers, optional headers, section headers, line records, symbols, aux entries, storage classes, type encodings, section flags, and PE-specific directory information.

## Important APIs/Data Structures
Key structures include `internal_extra_pe_filehdr`, `internal_filehdr`, `internal_extra_pe_aouthdr`, `internal_aouthdr`, `internal_scnhdr`, `internal_lineno`, `internal_syment`, and internal aux-entry forms. Important constants include `F_*` file flags, PE data-directory indexes, image-base defaults, `C_*` storage classes, `STYP_*` section flags, `N_*` special section numbers, `T_*` base types, and derived type masks.

## Control Flow
External COFF records are swapped into these internal structures before higher-level BFD logic works on them. Linkers, object readers, and writers inspect internal flags/classes/types, modify section and symbol state, then swap the internal records back to target byte order when emitting files.

## Dependencies
This header depends on BFD scalar types such as `bfd_vma`, `bfd_signed_vma`, and `bfd_size_type`. It also has platform compatibility handling for old compilers that lack `signed`.

## Integration Points
All COFF backends need this internal model when translating from the architecture-specific external headers. PE-aware targets use the extra PE file and optional header structures for image base, section alignment, subsystem, stack/heap sizes, and data directories.

## Risks
The header collects many target dialect constants with overlapping numeric values. A symbol storage class can mean different things for generic COFF, PE, AIX/XCOFF, ARM/Thumb, or ECOFF contexts. Internal and external structures must stay aligned with swap routines or object writing breaks silently.

## Test/Build Signals
Signals include successful COFF/PE backend builds, object dump/readelf-style inspection of emitted headers, storage-class round trips, PE optional-header validation, and regression tests for section flags, weak symbols, COMDAT, line records, and long symbol names.
