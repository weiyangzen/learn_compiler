# Research: sources/uclibc-ng/ldso/ldso/avr32/dl-startup.h

## Purpose
Provides AVR32 dynamic-loader entry assembly, GOT bootstrap relocation, and bootstrap relocation handling.

## Important APIs/Data Structures
Defines `_start`, `GET_ARGV`, `NO_FUNCS_BEFORE_BOOTSTRAP`, `PERFORM_BOOTSTRAP_GOT`, `and PERFORM_BOOTSTRAP_RELOC`.

## Control Flow
Startup passes the stack to `_dl_start`, `saves the returned user entry`, `computes GOT base`, `adjusts argc/argv using _dl_skip_args`, `loads _dl_fini`, `and jumps to the program. PERFORM_BOOTSTRAP_GOT adjusts GOT entries because the linker does not emit relative relocations for all GOT entries. Bootstrap relocation handles R_AVR32_NONE`, `GLOB_DAT`, `JMP_SLOT`, `and RELATIVE`.

## Dependencies
Depends on AVR32 registers and assembly syntax, `_dl_start`, `_dl_skip_args`, `_dl_fini`, `_dl_exit`, `DT_AVR32_GOTSZ_IDX`, and ELF relocation constants.

## Integration Points
Included by generic loader startup for AVR32. It supplies AVR32-specific early GOT repair before normal relocation can use the loader safely.

## Risks
The GOT repair loop assumes `r6` holds the GOT base and that `DT_AVR32_GOTSZ_IDX` is populated. Bootstrap relocation emits fatal diagnostics and exits on unexpected relocation types.

## Test/Build Signals
AVR32 dynamic startup tests should verify GOT relocation, direct loader invocation, and successful transfer to the application entry.
