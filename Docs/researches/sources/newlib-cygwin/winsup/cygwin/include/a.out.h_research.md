# Research: sources/newlib-cygwin/winsup/cygwin/include/a.out.h

## Purpose
Defines legacy COFF/a.out and PE/COFF header structures, constants, and macros for Cygwin consumers that inspect or emit executable object formats.

## Important APIs/Data Structures
Key structures include `external_filehdr`, `AOUTHDR`, `external_scnhdr`, `external_lineno`, `external_syment`, `external_auxent`, `external_reloc`, `external_PE_filehdr`, and `PEAOUTHDR`. Macros define machine magics, file flags, section names, symbol sizes, PE machine/subsystem constants, section characteristics, COMDAT selection codes, and type tests such as `ISPTR`, `ISFCN`, and `ISARY`.

## Control Flow
This header has no runtime control flow. Preprocessor branches select PE-specific definitions when `COFF_IMAGE_WITH_PE` is defined and expose C linkage for C++ consumers.

## Dependencies
It depends only on `<stdint.h>`. Consumers depend on packed-on-disk structure sizes expressed by macros such as `FILHSZ`, `AOUTSZ`, `SCNHSZ`, `SYMESZ`, and `AUXESZ`.

## Integration Points
Object-file tools, compatibility code, or headers expecting Unix `a.out.h` can include this file for Cygwin's COFF/PE representation. It also mirrors constants used by PE parsers and linkers.

## Risks
These structures describe binary file formats; changing field widths, order, or size macros breaks ABI/file parsing. Some definitions are legacy and may not match modern Windows loader extensions beyond the constants present here.

## Test/Build Signals
Build tests should compile C and C++ consumers including `<a.out.h>`. Format tests can validate `FILHSZ`, `AOUTSZ`, `SCNHSZ`, `LINESZ`, `SYMESZ`, and `RELSZ` against known COFF/PE fixtures.
