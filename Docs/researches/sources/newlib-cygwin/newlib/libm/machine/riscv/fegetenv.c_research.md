# Research: sources/newlib-cygwin/newlib/libm/machine/riscv/fegetenv.c

## Purpose

`{path}` implements RISC-V `fegetenv` by reading the floating-point control/status register into a `fenv_t` object on hard-float targets.

## Important APIs/Data Structures

- Public entry point: `fegetenv(fenv_t *envp)`.
- Uses the RISC-V `fcsr` CSR as the saved environment payload.
- Returns zero for success.
- Soft-float builds compile out CSR access.

## Control Flow

The hard-float path reads `fcsr` with inline assembly and stores it through `envp`. The soft-float path does no register access and returns zero.

## Dependencies

It depends on `<fenv.h>`, `<stddef.h>`, `riscv_math.h`, and assembler support for RISC-V CSR reads.

## Integration Points

The saved `fenv_t` value is consumed by RISC-V environment restore/update routines and by callers that manage exception flags and rounding mode explicitly.

## Risks

The function assumes `fenv_t` can hold the raw `fcsr` value. Passing a null `envp` is not guarded locally. Soft-float behavior cannot capture real hardware state.

## Test/Build Signals

Build signals include hard-float CSR assembly and soft-float compilation. Runtime tests should set rounding and flags, call `fegetenv`, and confirm the saved value restores equivalent state through companion APIs.
