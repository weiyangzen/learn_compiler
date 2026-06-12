# Research: sources/uclibc-ng/ldso/ldso/powerpc/resolve.S

## Purpose
Provides the PowerPC assembly resolver entry `_dl_linux_resolve` for lazy PLT binding.

## Important APIs and Data Structures
Exports `_dl_linux_resolve` and references `_dl_linux_resolver`. It preserves user call registers according to PowerPC ABI requirements while the C resolver patches PLT state.

## Control Flow
An unresolved PLT sequence branches to `_dl_linux_resolve`. The trampoline saves registers, calls `_dl_linux_resolver` with module and relocation metadata, restores state, and branches to the resolved function.

## Dependencies
Depends on PowerPC calling conventions, PLT layout built by `_dl_init_got`, and the C resolver in `powerpc/elfinterp.c`.

## Integration Points
Installed into generated PLT resolver code and paired with PowerPC GOT/PLT initialization.

## Risks
PowerPC lazy binding depends on exact register and link-register handling. Incorrect restoration can corrupt the original call frame.

## Test and Build Signals
Build PowerPC assembly and run a program that lazily binds external functions. Repeated calls should no longer enter the resolver.
