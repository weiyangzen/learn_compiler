# Research: sources/uclibc-ng/libm/sparc/fpu_control.h

## Purpose
- Defines SPARC FPU control-word constants, masks, default modes, and inline assembly accessors for the floating-point state register.
- It is the low-level contract used by fenv code and other libm internals to interpret SPARC rounding and exception bits.

## Important APIs/Data Structures
- This header primarily exposes macros rather than ordinary functions.
- Included headers: `<features.h>`, `<bits/wordsize.h>`.
- Important macros include: `_FPU_80BIT`, `_FPU_CONTROL_H`, `_FPU_DEFAULT`, `_FPU_DOUBLE`, `_FPU_EXTENDED`, `_FPU_GETCW`, `_FPU_IEEE`, `_FPU_MASK_IM`, `_FPU_MASK_OM`, `_FPU_MASK_PM`, `_FPU_MASK_UM`, `_FPU_MASK_ZM`, `_FPU_RC_DOWN`, `_FPU_RC_NEAREST`, `_FPU_RC_UP`, `_FPU_RC_ZERO`, `_FPU_RESERVED`, `_FPU_SETCW`, `_FPU_SINGLE`.

## Control Flow
- Macros map public-style concepts onto FSR bit positions, including exception masks, accrued exception bits, and rounding control.
- `_FPU_GETCW` stores the FSR through `st %%fsr`; `_FPU_SETCW` reloads it through `ld`/`ldx` depending on word size.
- No runtime branching exists; behavior is supplied through macro expansion and inline assembly.

## Dependencies
- Depends on SPARC register layout and compiler support for the inline assembly constraints used here.
- Included by SPARC fenv implementation files and, for barriers, by math code that needs strict floating-point side effects.

## Integration Points
- Provides the private layer that lets public fenv functions remain small and consistent across SPARC files.
- The macros and inline helpers must match `<fenv.h>` bit definitions used by callers and tests.

## Risks
- Incorrect bit-position constants can break every SPARC fenv function at once.
- Compiler or assembler constraint changes can alter whether the intended hardware register is read or written.
- Barrier helpers are subtle because removing or weakening them can pass numerical tests while losing required exception behavior.

## Test/Build Signals
- Build participation is through the uClibc libm source lists and architecture `Makefile.arch` filters; successful compilation depends on the target ABI headers selected by the top-level build.
- Configuration-sensitive branches should be checked under the relevant `__UCLIBC_*`, long-double, and fenv options.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
