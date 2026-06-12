# Research: sources/uclibc-ng/ldso/ldso/riscv32/resolve.S

## Purpose
Provides the 32-bit RISC-V assembly veneer `_dl_linux_resolve` used by PLT lazy binding.

## Important APIs and Data Structures
Exports `_dl_linux_resolve`. The PLT header passes resolver arguments in temporary registers, and the veneer calls `_dl_linux_resolver`.

## Control Flow
An unresolved PLT entry enters the veneer, which saves the original call context, moves PLT-provided metadata into C-call arguments, calls the resolver, restores state, and jumps to the resolved function.

## Dependencies
Depends on `<features.h>`, `<sysdep.h>`, `<sys/asm.h>`, `RISC-V calling conventions`, `and the C resolver in riscv32/elfinterp.c`.

## Integration Points
Works with GOT entries initialized by `INIT_GOT` and linker-generated RISC-V PLT headers.

## Risks
Temporary-register handling must match the PLT ABI. Stack alignment and saved registers must preserve the interrupted user call.

## Test and Build Signals
Build riscv32 assembly and run a program that lazily binds a DSO function. First-call resolver entry and subsequent direct calls validate the path.
