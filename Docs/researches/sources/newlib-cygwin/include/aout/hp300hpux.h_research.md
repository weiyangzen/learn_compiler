# Research: sources/newlib-cygwin/include/aout/hp300hpux.h

## Purpose
This header describes HP 300 HP-UX external a.out records and custom offset rules. It supports reading HP-UX object files and executables whose headers, symbols, relocations, and optional extension headers differ from the generic GNU a.out format.

## Important APIs/Data Structures
Important structures are `struct hp300hpux_exec_bytes`, `struct hp300hpux_nlist_bytes`, `struct hp300hpux_reloc`, and `struct hp300hpux_header_extension`. Important constants include `EXEC_BYTES_SIZE` of 64, `EXTERNAL_NLIST_SIZE` of 10, `EXTERNAL_EXTENSION_HEADER_SIZE`, `HPUX_DOT_O_MAGIC`, `OMAGIC`, `NMAGIC`, `ZMAGIC`, HP machine IDs, `TARGET_PAGE_SIZE`, `SEGMENT_SIZE`, and `TEXT_START_ADDR`. Offset macros include `N_DATOFF`, `N_PASOFF`, `N_SYMOFF`, `N_SUPOFF`, `N_TRELOFF`, `N_DRELOFF`, `N_EXTHOFF`, `N_STROFF`, plus GNU-symbol-table variants.

## Control Flow
The preprocessor fixes `N_HEADER_IN_TEXT` to zero, validates magic and machine type, and customizes `N_DATADDR` to treat HP-UX dot-o and `OMAGIC` as contiguous text/data while aligning pure and demand-paged files. File offsets advance through HP-specific Pascal, symbol, supplementary, relocation, extension, and string-table positions.

## Dependencies
The header depends on generic a.out macros and fields such as `N_MAGIC`, `N_MACHTYPE`, `N_TXTOFF`, `N_TXTSIZE`, and `struct exec`. It uses `bfd_vma` in address alignment expressions.

## Integration Points
It integrates with BFD a.out code that must distinguish HP-UX native symbol and relocation tables from GNU symbol table layouts. The `N_GNU_*` offset macros provide alternate paths for files carrying GNU-style symbol information.

## Risks
The file notes that BFD does not distinguish HP-UX object magic from impure executable magic in the same way HP-UX does, so `HPUX_DOT_O_MAGIC` is a compatibility patch. `N_STROFF` is hardcoded to zero for native tables, and consumers must know when the GNU offset variants apply.

## Test/Build Signals
Tests should parse known HP-UX dot-o and executable samples, verify 64-byte exec headers and 10-byte symbol records, and compare native versus GNU relocation/symbol offsets. Compile checks should ensure required generic macros and BFD types are visible.
