# Research: sources/newlib-cygwin/include/aout/sun4.h

## Purpose
This header defines SPARC/Sun a.out target constants and SunOS 4 dynamic-linking data structures. It customizes generic a.out page, segment, text-address, and shared-library behavior for Sun-3/Sun-4 style files.

## Important APIs/Data Structures
Key macros include `TARGET_PAGE_SIZE`, `SEG_SIZE_SPARC`, `SEG_SIZE_SUN3`, `TEXT_START_ADDR`, `N_HEADER_IN_TEXT`, `N_SEGSIZE`, `N_SHARED_LIB`, and `N_TXTADDR`. Dynamic-linking structures include `struct external_sun4_dynamic`, `struct internal_sun4_dynamic_link`, and `struct external_sun4_dynamic_link`. The internal dynamic link structure models loaded object lists, needed library lists, library search rules, GOT, PLT, relocations, hash tables, dynamic symbols, string table, text size, and PLT size.

## Control Flow
There is no executable logic, but the macros branch on `N_MACHTYPE`, `N_MAGIC`, `a_entry`, and `a_text`. Segment size differs for `M_SPARC` and `M_68020`. Shared-library detection uses an entry point below `TEXT_START_ADDR` and a text size at least as large as the exec header.

## Dependencies
This header depends on generic a.out macros and constants such as `N_MACHTYPE`, `M_SPARC`, `M_68020`, `N_MAGIC`, `OMAGIC`, `ZMAGIC`, and `EXEC_BYTES_SIZE`. The external structures use `bfd_byte`.

## Integration Points
It integrates with BFD and related tools that parse SunOS a.out executables, especially dynamically linked SunOS 4 files whose first symbol is `__DYNAMIC`. The dynamic-link structs document how runtime linker metadata is located and interpreted.

## Risks
The dynamic linker metadata mixes file offsets and virtual addresses, and the comments note uncertainty in several size calculations. The macros include SunOS shared-library entry-point heuristics that can misclassify unusual files. The SPARC page-size constant is historical and may not represent every SPARC system.

## Test/Build Signals
Tests should validate text address and segment size for SPARC and m68k machine types, plus parsing of known SunOS 4 dynamic structures. Object inspection should confirm GOT, PLT, relocation, hash, symbol, and string-table fields are decoded in the expected byte order.
