# Research: sources/uclibc-ng/ldso/ldso/nios2/resolve.S

## Purpose
Provides Nios II PLT trampoline assembly for lazy binding.

## Important APIs and Data Structures
Exports `_dl_linux_resolve`. The PLT passes original call arguments, a shared-library identifier from the GOT, and a relocation index scaled by entry size.

## Control Flow
The trampoline saves call state, calls `_dl_linux_resolver`, updates the PLT GOT entry through the C resolver path, restores the call frame, and transfers to the resolved target.

## Dependencies
Depends on Nios II register conventions, `_gp_got`, PLT/GOT layout, and `_dl_linux_resolver` in `nios2/elfinterp.c`.

## Integration Points
Works with `INIT_GOT` in `nios2/dl-sysdep.h` and the generic lazy relocation parser.

## Risks
Incorrect GP reconstruction or relocation-index interpretation breaks every first-call PLT binding. Register preservation must account for original function arguments.

## Test and Build Signals
Build Nios II assembly and run a dynamically linked executable with lazy external calls. The first call should patch the PLT slot and later calls should bypass the resolver.
