# Research: sources/uclibc-ng/libm/i386/feholdexcpt.c

## Purpose

`feholdexcept` saves the x87 environment, masks all exceptions, and clears pending exception flags.

## Important APIs and Data Structures

The API is `feholdexcept(fenv_t *envp)`. It updates `fenv_t.__control_word` and `fenv_t.__status_word` in a temporary x87 environment image.

## Control Flow

It saves the environment with `fnstenv`, copies it to the caller, sets all exception mask bits, clears low status exception bits, reloads with `fldenv`, and returns zero.

## Dependencies

These i386 files depend on `<fenv.h>` and x87 inline assembly instructions such as `fnstenv`, `fldenv`, `fnstcw`, `fldcw`, `fnstsw`, and `fwait`. Some files include `<unistd.h>`, `<math.h>`, or `<assert.h>`, and disabled `#if 0` blocks show planned or inherited SSE/MXCSR handling that is not active here.

## Integration Points

The file is part of the i386 architecture fenv implementation selected by `i386/Makefile.arch` when `UCLIBC_HAS_FENV=y`. It operates on the x87 `fenv_t` layout and supplies public C fenv/libm symbols.

## Risks

Risks include x87 side effects of `fnstenv`, inverted exception-mask semantics, lack of active MXCSR/SSE handling, and ABI dependence on the exact `fenv_t` memory layout.

## Test and Build Signals

Useful signals are i386 libm builds with fenv enabled, ABI checks that `fenv_t` matches the x87 28-byte environment where asserted, and runtime tests for x87 exception flags, masks, rounding modes, `FE_DFL_ENV`, `FE_NOMASK_ENV`, and signed exception behavior.
