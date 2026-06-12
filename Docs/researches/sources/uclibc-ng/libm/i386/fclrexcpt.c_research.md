# Research: sources/uclibc-ng/libm/i386/fclrexcpt.c

## Purpose

`feclearexcept` clears selected x87 floating-point exception status flags.

## Important APIs and Data Structures

The API is `feclearexcept(int excepts)`. It manipulates `fenv_t.__status_word` because x87 lacks an instruction to load only the status word.

## Control Flow

It masks the request, stores the x87 environment with `fnstenv`, clears selected status bits in the temporary environment, reloads it with `fldenv`, and returns zero.

## Dependencies

These i386 files depend on `<fenv.h>` and x87 inline assembly instructions such as `fnstenv`, `fldenv`, `fnstcw`, `fldcw`, `fnstsw`, and `fwait`. Some files include `<unistd.h>`, `<math.h>`, or `<assert.h>`, and disabled `#if 0` blocks show planned or inherited SSE/MXCSR handling that is not active here.

## Integration Points

The file is part of the i386 architecture fenv implementation selected by `i386/Makefile.arch` when `UCLIBC_HAS_FENV=y`. It operates on the x87 `fenv_t` layout and supplies public C fenv/libm symbols.

## Risks

Risks include x87 side effects of `fnstenv`, inverted exception-mask semantics, lack of active MXCSR/SSE handling, and ABI dependence on the exact `fenv_t` memory layout.

## Test and Build Signals

Useful signals are i386 libm builds with fenv enabled, ABI checks that `fenv_t` matches the x87 28-byte environment where asserted, and runtime tests for x87 exception flags, masks, rounding modes, `FE_DFL_ENV`, `FE_NOMASK_ENV`, and signed exception behavior.
