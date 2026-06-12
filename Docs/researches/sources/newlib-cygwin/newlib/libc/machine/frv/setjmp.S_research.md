# Research: sources/newlib-cygwin/newlib/libc/machine/frv/setjmp.S

## Purpose
Implements FR-V `setjmp` and `longjmp`, including optional wide GPR and FPR register sets.

## Important APIs/Data Structures
Exports `EXT(setjmp)` and `EXT(longjmp)` through `<frv-asm.h>` naming. The buffer stores `gr16-gr31`, optional `gr48-gr63`, optional `fr16-fr31`/`fr48-fr63`, plus `lr`, `sp`, and `fp`.

## Control Flow
`setjmp` stores all configured nonvolatile state and returns zero. `longjmp` restores the configured state, reinstalls `lr`, `sp`, and `fp`, then returns `val` or one if `val` is zero.

## Dependencies
Depends on FR-V assembler mnemonics, `<frv-asm.h>`, feature macros `__FRV_GPR__` and `__FRV_FPR__`, and exact ABI buffer sizing.

## Integration Points
Built as FR-V target support for libc nonlocal jumps.

## Risks
Risks include variant-dependent buffer layouts, floating-point save availability, and conditional return-value logic using condition codes.

## Test/Build Signals
Build for FR-V variants with 32/64 GPR and with/without FPR if supported. Runtime should validate register/FPR preservation and zero conversion.
