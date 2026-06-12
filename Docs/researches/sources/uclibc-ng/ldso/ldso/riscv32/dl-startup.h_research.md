# Research: sources/uclibc-ng/ldso/ldso/riscv32/dl-startup.h

## Purpose
Defines RISC-V 32-bit dynamic-loader startup assembly and bootstrap relocation support.

## Important APIs and Data Structures
Defines `STRINGXP`, `GET_ARGV`, `NO_FUNCS_BEFORE_BOOTSTRAP`, `PERFORM_BOOTSTRAP_RELOC`, `and DL_UPDATE_LOADADDR_HDR. Uses ElfW(Addr)` and ELF relocation records.

## Control Flow
Startup assembly enters `_dl_start`, then the loader transfers to user code after relocation. `PERFORM_BOOTSTRAP_RELOC` handles `R_RISCV_NONE` and `R_RISCV_JUMP_SLOT`; unsupported bootstrap relocations call `_dl_exit`.

## Dependencies
Depends on `<features.h>`, `<sys/asm.h>`, RISC-V assembly conventions, ELF relocation constants, and generic startup code.

## Integration Points
Included by generic startup for 32-bit RISC-V and paired with `riscv32/dl-sysdep.h` and resolver assembly.

## Risks
The bootstrap relocation set is minimal and must match ldso linker output. Load-address header updates must preserve correct base computations for PIE-style loader placement.

## Test and Build Signals
Build riscv32 ldso and run a dynamically linked executable. Signals include successful loader self-relocation, correct argv extraction, and user entry.
