# Research: sources/uclibc-ng/libm/i386/feenablxcpt.c

## Purpose

`feenableexcept` unmasks selected x87 floating-point exceptions and returns the old enabled set.

## Important APIs and Data Structures

The API is `feenableexcept(int excepts)`. It uses the x87 control word, where clearing a mask bit enables the corresponding exception.

## Control Flow

It reads the control word, computes old enabled exceptions, clears requested mask bits, loads the updated control word, and returns the old set.

## Dependencies

These i386 files depend on `<fenv.h>` and x87 inline assembly instructions such as `fnstenv`, `fldenv`, `fnstcw`, `fldcw`, `fnstsw`, and `fwait`. Some files include `<unistd.h>`, `<math.h>`, or `<assert.h>`, and disabled `#if 0` blocks show planned or inherited SSE/MXCSR handling that is not active here.

## Integration Points

The file is part of the i386 architecture fenv implementation selected by `i386/Makefile.arch` when `UCLIBC_HAS_FENV=y`. It operates on the x87 `fenv_t` layout and supplies public C fenv/libm symbols.

## Risks

Risks include x87 side effects of `fnstenv`, inverted exception-mask semantics, lack of active MXCSR/SSE handling, and ABI dependence on the exact `fenv_t` memory layout.

## Test and Build Signals

Useful signals are i386 libm builds with fenv enabled, ABI checks that `fenv_t` matches the x87 28-byte environment where asserted, and runtime tests for x87 exception flags, masks, rounding modes, `FE_DFL_ENV`, `FE_NOMASK_ENV`, and signed exception behavior.
