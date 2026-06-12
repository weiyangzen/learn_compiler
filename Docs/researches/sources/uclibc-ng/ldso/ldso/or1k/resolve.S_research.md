# Research: sources/uclibc-ng/ldso/ldso/or1k/resolve.S

## Purpose
Provides the or1k assembly trampoline `_dl_linux_resolve` for lazy PLT binding.

## Important APIs and Data Structures
Exports `_dl_linux_resolve` and passes module plus relocation metadata to `_dl_linux_resolver`.

## Control Flow
The unresolved PLT path enters the trampoline, which preserves required registers, calls the C resolver, and resumes execution at the resolved function.

## Dependencies
Depends on or1k calling convention, PLT/GOT ABI, and `or1k/elfinterp.c`.

## Integration Points
Works with GOT entries initialized by `or1k/dl-sysdep.h` and lazy relocation parsing in the C interpreter.

## Risks
Register clobbers or relocation-index mistakes affect first-call binding. Branch delay semantics must be preserved.

## Test and Build Signals
Build or1k assembly and run a dynamically linked program with lazy PLT calls.
