# Research: sources/uclibc-ng/ldso/ldso/m68k/resolve.S

## Purpose
Defines the m68k lazy-binding resolver trampoline `_dl_linux_resolve`.

## Important APIs and Data Structures
Exports `_dl_linux_resolve` and calls the C resolver `_dl_linux_resolver` with the module pointer and relocation index supplied by the PLT/GOT sequence.

## Control Flow
An unresolved m68k PLT entry transfers control here. The trampoline saves required call state, forms the resolver arguments, calls `_dl_linux_resolver`, restores state, and returns through the resolved function address path.

## Dependencies
Depends on the m68k calling convention, GOT layout from `INIT_GOT`, and relocation semantics implemented in `m68k/elfinterp.c`.

## Integration Points
This assembly file links the m68k PLT ABI to the generic dynamic loader lazy resolution interface.

## Risks
Stack-frame or register preservation errors affect the original function call. Relocation-index scaling must match the ELF relocation entry size expected by `_dl_linux_resolver`.

## Test and Build Signals
Build with m68k assembler support and run a dynamically linked program that lazily binds an external function. Repeated calls should use the patched PLT/GOT path after the first resolution.
