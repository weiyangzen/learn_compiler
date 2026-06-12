# Research: sources/uclibc-ng/ldso/ldso/sparc/dl-startup.h

## Purpose
Supplies SPARC-specific startup assembly and bootstrap relocation logic for `dl-startup.c`. It defines `_start`, calls `_dl_start`, transfers to `_dl_start_user`, and prepares the user entry point and finalizer.

## Important APIs/Data Structures
Defines `_start`, `_dl_start_user`, `GET_ARGV`, `and PERFORM_BOOTSTRAP_RELOC. It handles R_SPARC_32`, `R_SPARC_GLOB_DAT`, `R_SPARC_JMP_SLOT`, `R_SPARC_RELATIVE`, `R_SPARC_WDISP30`, `and R_SPARC_NONE` during early loader relocation.

## Control Flow
Startup assembly creates scratch stack space, passes the argument block to `_dl_start`, computes the PIC register from the GOT, saves the user entry point, checks `_dl_skip_args`, loads `_dl_fini` into the ABI finalizer register, restores stack space, and jumps to the program entry.

## Dependencies
Depends on SPARC register conventions, `_dl_start`, `_dl_skip_args`, `_dl_fini`, `_GLOBAL_OFFSET_TABLE_`, `and _dl_exit`. Bootstrap relocation depends on RELA addends being available.

## Integration Points
Included by common dynamic-loader startup code for SPARC. It complements `sparc/dl-sysdep.h`, `sparc/resolve.S`, `and sparc/elfinterp.c`.

## Risks
Early startup runs before normal C runtime assumptions hold, so stack and PIC-register mistakes are fatal. The bootstrap relocation macro supports only the relocation types needed by the loader itself; unexpected types call `_dl_exit(1)`.

## Test/Build Signals
SPARC ldso startup assembly must compile and link. Runtime smoke tests should execute a dynamically linked program, run the loader directly with skipped args, and verify early relocations before libc initialization.
