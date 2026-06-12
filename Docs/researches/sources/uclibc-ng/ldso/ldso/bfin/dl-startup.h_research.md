# Research: sources/uclibc-ng/ldso/ldso/bfin/dl-startup.h

## Purpose
Defines the Blackfin FDPIC `_start` assembly and startup macros that bridge the kernel-provided load maps into the generic dynamic loader bootstrap.

## Important APIs/Data Structures
Defines `DL_START`, `GET_ARGV`, `PERFORM_BOOTSTRAP_RELOC`, `and START. Uses struct elf32_fdpic_loadmap`, `struct funcdesc_value`, `__ROFIXUP_LIST__`, `__ROFIXUP_END__`, `___self_reloc`, `_dl_start`, `_dl_fini`, `and _dl_elf_main`.

## Control Flow
Startup saves the program, interpreter, and dynamic-section load-map registers, computes the runtime ROFIXUP range, calls `___self_reloc`, initializes PIC/GOT registers, then calls `_dl_start`. After the loader returns, it builds the main program function descriptor and jumps to the user entry.

## Dependencies
Depends on the Blackfin FDPIC ABI: `P0`, `P1`, `and P2 contain executable load map`, `interpreter load map`, `and dynamic pointer. Relocation handling supports R_BFIN_BYTE4_DATA and R_BFIN_FUNCDESC_VALUE`.

## Integration Points
Included by `dl-startup.c`, which supplies the common `_dl_start` body. The `START` macro transfers control using the executable module's GOT value.

## Risks
The assembly assumes linker-provided ROFIXUP ordering and exact register contracts. Unsupported bootstrap relocations terminate early with `_dl_exit(1)`.

## Test/Build Signals
Assembler/linker must provide ROFIXUP symbols and Blackfin FDPIC relocation names. Runtime tests should validate direct execution through the interpreter and correct function descriptor handoff to the executable.
