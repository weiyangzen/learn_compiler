# Research: sources/newlib-cygwin/include/coff/we32k.h

## Purpose
`coff/we32k.h` defines classic COFF constants for WE32K objects, including file flags, accepted magic numbers, special sections, and relocation record layout.

## Important APIs/Data Structures
The file defines `L_LNNO_SIZE`, flags `F_RELFLG`, `F_EXEC`, `F_LNNO`, `F_LSYMS`, `F_BM32B`, and `F_BM32MAU`, magic values `WE32KMAGIC`, `FBOMAGIC`, `MTVMAGIC`, `RBOMAGIC`, and predicate `WE32KBADMAG`. It also defines section names `.tv`, `.init`, `.fini`, `struct external_reloc`, `RELOC`, and `RELSZ`.

## Control Flow
There is no function flow. Object readers use `WE32KBADMAG` to accept several historical WE32K magic values and use `RELSZ` to parse relocation entries.

## Dependencies
It depends on `coff/external.h` and BFD COFF conventions for external records and file-header flags.

## Integration Points
The section-name macros tie into transfer-vector and initialization/finalization section handling. The relocation structure is consumed by WE32K BFD relocation code.

## Risks
Multiple accepted magic values make it easy to accidentally treat reserved or transfer-vector variants the same as plain objects. The file redefines common COFF flags locally, so include ordering must avoid conflicting definitions.

## Test/Build Signals
Test signals are WE32K target compilation, magic acceptance/rejection checks for all four magic values, and relocation parsing of 10-byte records.
