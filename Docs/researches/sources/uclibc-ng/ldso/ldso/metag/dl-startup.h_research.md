# Research: sources/uclibc-ng/ldso/ldso/metag/dl-startup.h

## Purpose
Defines Meta loader entry assembly and bootstrap relocation handling.

## Important APIs and Data Structures
Important definitions are the `_start/__start assembly entry`, `GET_ARGV`, `and PERFORM_BOOTSTRAP_RELOC. The relocation macro consumes ELF_RELOC`, relocation addresses, symbol values, and load base.

## Control Flow
The entry assembly calls `__dl_start`, `then prepares the return path into the application and finalizer. Bootstrap relocation handles R_METAG_GLOB_DAT`, `R_METAG_JMP_SLOT`, `R_METAG_ADDR32`, `R_METAG_RELATIVE`, `R_METAG_RELBRANCH`, `and R_METAG_NONE; unsupported types call _dl_exit`.

## Dependencies
Depends on Meta assembly syntax, GOT-relative addressing, `ELF32_R_TYPE`, relocation constants, and the generic startup code that invokes the macros.

## Integration Points
Included by the generic startup implementation for Meta builds. It supplies the ABI-specific handoff from the kernel stack to C loader code and then to user code.

## Risks
Meta branch relocation and GOT-relative address calculations are sensitive to instruction encoding. Startup failures happen before the loader has full diagnostics.

## Test and Build Signals
Build Meta ldso and run a dynamically linked executable. Signals include successful loader self-relocation and correct application entry with expected argv values.
