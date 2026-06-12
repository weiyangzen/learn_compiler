# Research: sources/newlib-cygwin/newlib/libm/machine/xtensa/fegetexcept.c

## Purpose
Implements Xtensa floating-point environment operation(s) for `fegetexcept` using Xtensa FP control/status registers when FP or DFP is present.

## Important APIs/Data Structures
Exports `fegetexcept`, `feenableexcept`, `fedisableexcept`. Important fenv types/macros referenced include `fenv_t`, `fexcept_t`, `FE_ALL_EXCEPT`, and Xtensa `_FE_*` masks where present.

## Control Flow
Reads the enable bits from the FP control/status state; the enable/disable helpers validate exception masks, update exception-enable bits, and write the control register.

## Dependencies
Includes `xtensa/config/core-isa.h`, `fenv.h`. Observed register/intrinsic usage includes `asm`.

## Integration Points
Compiled through the Xtensa machine `Makefile.inc`; guarded by `XCHAL_HAVE_FP || XCHAL_HAVE_DFP`, so non-FP cores do not emit these definitions from this file.

## Risks
Risks include incorrect bit offsets, invalid-mask validation gaps, and inline assembly constraint mistakes. Because several files define paired APIs, duplicate or missing source-list entries can change the visible fenv surface.

## Test/Build Signals
Build signal is successful Xtensa compilation with a core ISA header defining FP/DFP capabilities. Runtime tests should exercise every `FE_*` bit, rounding-mode transitions, environment save/restore, and invalid-mask error returns.

## Source Notes
The listed source has 68 lines. Local includes: `xtensa/config/core-isa.h`, `fenv.h`. Local exported/defined functions detected: `fegetexcept`, `feenableexcept`, `fedisableexcept`.

