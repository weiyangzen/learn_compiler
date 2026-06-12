# Research: sources/newlib-cygwin/newlib/libc/machine/mips/machine/fenv-softfloat.h

## Purpose

`fenv-softfloat.h` supplies placeholder inline `<fenv.h>` behavior for MIPS soft-float configurations without direct FPU state.

## Important APIs and Data Structures

The APIs mirror the standard fenv functions plus BSD-visible exception-mask helpers, but most return success with no persistent exception state. `feraiseexcept` reports failure for nonzero masks, and `fegetround` returns `FE_TONEAREST` when available.

## Control Flow

The functions are straight-line stubs: arguments are accepted, state is not stored, and fixed return values are produced. `feupdateenv` has a special failure path for `FE_NOMASK_ENV` when all exceptions are nonzero.

## Dependencies

It depends on `<errno.h>` and on the including architecture fenv header to provide `fenv_t`, `fexcept_t`, `FE_*` constants, and `__fenv_static`.

## Integration Points

This header lets soft-float MIPS builds expose the fenv API even when no hardware exception or rounding register is available.

## Risks

The main risk is semantic weakness: callers may assume exception flags or rounding modes are tracked, but this implementation largely ignores them. Tests must distinguish API availability from full IEEE environment behavior.

## Test and Build Signals

Build signals are successful soft-float compilation without `cfc1`/`ctc1` instructions. Runtime signals are predictable stub returns and absence of crashes in software floating-point builds.
