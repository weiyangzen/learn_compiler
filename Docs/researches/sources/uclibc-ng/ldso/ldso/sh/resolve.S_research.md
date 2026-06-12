# Research: sources/uclibc-ng/ldso/ldso/sh/resolve.S

## Purpose
Provides the SuperH PLT lazy-binding trampoline `_dl_linux_resolve`. It saves caller state, adapts SH PIC ABI versus GNU PLT argument conventions, calls the C resolver, restores state, and jumps to the resolved function address.

## Important APIs/Data Structures
Exports `_dl_linux_resolve and references _dl_linux_resolver through the GOT. It saves general registers`, `the T flag`, `pr`, `and optionally FPU state when HAVE_FPU` is defined. The PLT-provided module/relocation arguments are moved into C ABI registers before the call.

## Control Flow
A first-time PLT call branches here. The trampoline pushes volatile state, determines whether the link-map address is in `r2` or `r0`, passes the relocation offset from `r1`, calls `_dl_linux_resolver`, restores registers and flags, and jumps through the returned address.

## Dependencies
Depends on SH register conventions, GOT-relative access to `_dl_linux_resolver`, and the C implementation in `sh/elfinterp.c`. FPU preservation depends on the `HAVE_FPU` build macro.

## Integration Points
Used by GOT/PLT initialization for SH objects. It is assembled into ldso/libdl so unresolved PLT entries can enter the architecture-neutral symbol lookup path.

## Risks
Register preservation is critical because the trampoline is transparent to the original caller. Misdetecting GNU versus SH PIC PLT layout corrupts resolver arguments. FPU-state conditional code must match the target ABI.

## Test/Build Signals
Assembler success for SH targets is the first signal. Runtime tests should call unresolved PLT functions with structure-return cases, FPU-enabled builds, and both lazy and already-resolved call paths.
