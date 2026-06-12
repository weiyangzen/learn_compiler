# Research: sources/uclibc-ng/ldso/ldso/metag/resolve.S

## Purpose
Implements the Meta lazy-binding assembly resolver entry `__dl_linux_resolve`.

## Important APIs and Data Structures
Exports `__dl_linux_resolve` and calls `_dl_linux_resolver(tpnt, reloc_entry)`. It preserves the original call context while passing PLT-provided resolver metadata.

## Control Flow
An unresolved PLT entry branches into this resolver. The assembly accounts for arguments pushed by the PLT, prepares C resolver arguments, invokes `_dl_linux_resolver`, restores state, and continues to the resolved target.

## Dependencies
Depends on Meta PLT ABI, stack layout, register conventions, and the C relocation resolver in `metag/elfinterp.c`.

## Integration Points
Connects Meta PLT entries initialized by `INIT_GOT` to the common C lazy resolution path.

## Risks
Incorrect stack adjustment around PLT-pushed arguments can corrupt user call arguments. Register preservation bugs can appear only during first-call lazy binding.

## Test and Build Signals
Build the Meta assembly and run a dynamically linked program with lazy binding enabled. First calls should resolve and later calls should use patched entries.
