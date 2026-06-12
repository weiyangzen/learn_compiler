# Research: sources/uclibc-ng/ldso/ldso/riscv64/dl-startup.h

## Purpose
Defines RISC-V 64-bit dynamic-loader startup assembly and bootstrap relocation support.

## Important APIs and Data Structures
Defines `STRINGXP`, `GET_ARGV`, `NO_FUNCS_BEFORE_BOOTSTRAP`, `PERFORM_BOOTSTRAP_RELOC`, `and DL_UPDATE_LOADADDR_HDR. Uses ElfW(Addr)` and ELF RELA records.

## Control Flow
Startup assembly enters `_dl_start` and later jumps to user code. Bootstrap relocation handles `R_RISCV_NONE` and `R_RISCV_JUMP_SLOT`; other types cause `_dl_exit`.

## Dependencies
Depends on `<features.h>`, `<sys/asm.h>`, RISC-V 64-bit assembly conventions, relocation constants, and generic startup code.

## Integration Points
Included by generic startup for riscv64 and paired with riscv64 sysdep, resolver, and interpreter code.

## Risks
Bootstrap relocation coverage must match linker output for the loader. Stack and argv interpretation must preserve the initial process ABI.

## Test and Build Signals
Build riscv64 ldso and run a dynamic executable. Confirm self-relocation, argv handling, and transition to user entry.
