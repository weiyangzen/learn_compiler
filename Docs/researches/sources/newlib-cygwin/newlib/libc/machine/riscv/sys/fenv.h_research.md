# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/sys/fenv.h

## Purpose
Defines the RISC-V machine floating-point environment constants and types.

## Important APIs/Data Structures
Defines `FE_INVALID`, `FE_DIVBYZERO`, `FE_OVERFLOW`, `FE_UNDERFLOW`, `FE_INEXACT`, rounding modes including `FE_TONEAREST_MM`, `FE_RMODE_MASK`, `fenv_t`, `fexcept_t`, `fe_dfl_env`, `fe_dfl_env_p`, and `FE_DFL_ENV`.

## Control Flow
No runtime flow. Preprocessor branches provide real exception/rounding constants only when `__riscv_flen` or `__riscv_zfinx` is present; otherwise exception support collapses to zero constants.

## Dependencies
Includes `stddef.h` and depends on RISC-V floating-feature macros.

## Integration Points
Used by generic fenv implementation and by code that needs architecture-specific exception and rounding values.

## Risks
Risks include mismapping FCSR bit positions, missing Zfinx/F extension combinations, and soft-float code expecting nonzero exception flags.

## Test/Build Signals
Build signals include preprocessing for hard-float, Zfinx, and no-FPU targets. Tests should set/get exception flags and rounding modes where hardware FCSR exists.
