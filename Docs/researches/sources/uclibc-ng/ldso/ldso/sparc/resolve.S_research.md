# Research: sources/uclibc-ng/ldso/ldso/sparc/resolve.S

## Purpose
Defines the SPARC lazy-binding trampoline `_dl_linux_resolve`. It converts PLT register state into arguments for `_dl_linux_resolver` and transfers control to the resolved symbol.

## Important APIs/Data Structures
Exports `_dl_linux_resolve`; calls `_dl_linux_resolver`; uses `%g1` for the module/link-map argument and `%o7` as the PLT return/context value. The result is returned in `%o0` and jumped to with `jmpl`.

## Control Flow
The PLT jumps here, `%o7 is copied to %o1`, `_dl_linux_resolver is called with %g1 in %o0`, `and the trampoline jumps to the resolved target address in %o0` while restoring the register window.

## Dependencies
Depends on SPARC register-window calling conventions and on `sparc/elfinterp.c` interpreting the PLT-derived relocation value.

## Integration Points
Installed into SPARC PLT/GOT setup by `sparc/dl-sysdep.h` and used by lazy relocation paths in the dynamic loader and libdl.

## Risks
The trampoline is tiny but ABI-critical: a wrong register handoff changes the relocation index or module pointer. Register-window behavior makes the final `restore` part of correctness, not just cleanup.

## Test/Build Signals
Successful SPARC assembly and lazy function binding are the key signals. A test should verify that a first call resolves and a second call uses the patched PLT.
