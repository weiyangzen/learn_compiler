# Research: sources/uclibc-ng/ldso/ldso/nds32/resolve.S

## Purpose
Provides the NDS32 assembly lazy resolver entry `_dl_linux_resolve`.

## Important APIs and Data Structures
Exports `_dl_linux_resolve` and passes PLT/GOT-provided module and relocation metadata to `_dl_linux_resolver`.

## Control Flow
The unresolved PLT path enters this trampoline, which preserves call state, invokes the C resolver, and returns to the resolved function.

## Dependencies
Depends on NDS32 calling conventions, linker PLT layout, GOT initialization, and `nds32/elfinterp.c`.

## Integration Points
Connects NDS32 PLT stubs to the loader relocation interpreter.

## Risks
Register preservation and stack layout must match the ABI. Errors manifest on the first lazy-bound call.

## Test and Build Signals
Build NDS32 assembly and run a dynamic program with lazy external calls; subsequent calls should use the patched target directly.
