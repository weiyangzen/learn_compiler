# Research: sources/uclibc-ng/ldso/ldso/riscv64/resolve.S

## Purpose
Provides the 64-bit RISC-V assembly veneer `_dl_linux_resolve` for lazy PLT binding.

## Important APIs and Data Structures
Exports `_dl_linux_resolve` and calls `_dl_linux_resolver`. PLT header metadata is passed through RISC-V temporary registers.

## Control Flow
The veneer saves user call state, moves module and relocation metadata into resolver arguments, calls the C resolver, restores state, and transfers to the resolved function address.

## Dependencies
Depends on `<features.h>`, `<sysdep.h>`, `<sys/asm.h>`, `RISC-V 64-bit calling conventions`, `and riscv64/elfinterp.c`.

## Integration Points
Integrated with riscv64 GOT initialization and linker-generated PLT headers.

## Risks
Register preservation and stack alignment must follow the 64-bit ABI exactly. Errors occur on first lazy-bound calls.

## Test and Build Signals
Build riscv64 assembly and run a dynamically linked program that resolves external functions lazily.
