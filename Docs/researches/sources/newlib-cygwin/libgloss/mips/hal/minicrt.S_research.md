# Research: sources/newlib-cygwin/libgloss/mips/hal/minicrt.S

## Purpose
Tiny startup object for minimal MIPS programs that need only BSS clearing, stack/GP setup, `main`, and optional return to a boot caller.

## Important APIs/data structures
Defines `_start` and weak alternative `__exit`. Uses linker symbols `_gp`, `__stack`, `_fbss`, and `_end`, and preserves the incoming return address in `s0`.

## Control flow
Entry optionally enables DSP status, saves boot return address, sets GP and SP, clears BSS, calls `main` with `argc=0`, calls `__exit` with the return value, restores RA, and returns to the boot environment. If no stronger `__exit` exists, the weak local implementation just returns.

## Dependencies
Depends on MIPS CP0, regdef, and asm headers.

## Integration points
Useful for very small HAL programs that do not need full constructors, heap setup, argument conversion, or exception registration.

## Risks
No constructors, destructors, heap initialization, or argument setup are provided. BSS clearing steps by words and assumes aligned boundaries.

## Test/build signals
Linker must provide `__stack` and data-section symbols. Runtime validation should confirm `main` executes and control returns or exits as expected.
