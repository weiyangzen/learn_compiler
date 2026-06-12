# Research: sources/uclibc-ng/ldso/ldso/arm/resolve.S

## Purpose
Provides ARM/Thumb/FDPIC lazy-binding trampoline `_dl_linux_resolve`.

## Important APIs/Data Structures
Defines register aliases `sl`, `fp`, `and ip`, `and implements _dl_linux_resolve` in ARM, Thumb, or FDPIC form depending on build macros.

## Control Flow
For non-FDPIC, the trampoline saves argument registers, derives module pointer and relocation index from GOT/PLT registers, calls `_dl_linux_resolver`, restores the original call state, and branches to the resolved target. FDPIC form handles function descriptor and GOT switching through `r9`/`r12`.

## Dependencies
Depends on `features.h`, `bits/arm_asm.h`, `bits/arm_bx.h`, `ARM PLT/GOT ABI`, `Thumb interworking`, `and _dl_linux_resolver in elfinterp.c`.

## Integration Points
Installed into GOT resolver slots by ARM `INIT_GOT`. Works with the resolver to patch GOT entries after first call.

## Risks
The relocation-index arithmetic is derived from ARM PLT layout and is easy to break. Stack alignment and restoration of `lr`, `ip`, and argument registers are required for transparent lazy binding.

## Test/Build Signals
Lazy binding tests should exercise ARM and Thumb callers, functions with several arguments, and FDPIC targets where supported.
