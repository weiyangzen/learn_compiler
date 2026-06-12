# Research: sources/uclibc-ng/ldso/ldso/microblaze/resolve.S

## Purpose
Provides the MicroBlaze assembly lazy-binding trampoline `_dl_linux_resolve`.

## Important APIs and Data Structures
Exports `_dl_linux_resolve` and calls `_dl_linux_resolver` with the object and relocation entry metadata from the PLT/GOT path.

## Control Flow
An unresolved PLT entry branches here. The trampoline saves the user call context, prepares resolver arguments, calls the C resolver, restores registers, and returns through the resolved destination.

## Dependencies
Depends on MicroBlaze register conventions, PLT layout, GOT initialization, and `_dl_linux_resolver` in `microblaze/elfinterp.c`.

## Integration Points
Connects MicroBlaze lazy PLT entries to the architecture relocation interpreter.

## Risks
Register preservation and relocation-index scaling must match the ABI exactly. Bugs appear on first external function calls under lazy binding.

## Test and Build Signals
Assembler success for MicroBlaze and runtime lazy binding of an external DSO function are the main signals.
