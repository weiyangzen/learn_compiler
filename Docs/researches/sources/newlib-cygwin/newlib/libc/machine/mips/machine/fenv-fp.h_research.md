# Research: sources/newlib-cygwin/newlib/libc/machine/mips/machine/fenv-fp.h

## Purpose

`fenv-fp.h` implements inline `<fenv.h>` operations for MIPS hard-float targets using the floating-point control/status register.

## Important APIs and Data Structures

The APIs are inline `feclearexcept`, `fegetexceptflag`, `fesetexceptflag`, `feraiseexcept`, `fetestexcept`, `fegetround`, `fesetround`, `fegetenv`, `feholdexcept`, `fesetenv`, `feupdateenv`, and BSD-visible exception-mask helpers. The central data values are `fenv_t`, `fexcept_t`, FCSR bits, `_FCSR_CAUSE_SHIFT`, `_ROUND_MASK`, and `_ENABLE_MASK`.

## Control Flow

Each function reads FCSR with `__cfc1`, masks or combines exception, cause, enable, and rounding fields, then writes FCSR with `__ctc1` when state changes. Environment functions copy the full FCSR value.

## Dependencies

It depends on definitions from `sys/fenv.h`, hard-float compiler mode, and inline assembly access to coprocessor register `$31`.

## Integration Points

This header is included by the public MIPS fenv implementation path for hard-float builds. It binds ISO C floating-point environment APIs to the MIPS hardware register layout.

## Risks

`feupdateenv` raises all saved FCSR exception bits through `feraiseexcept`, so incorrect masks can re-raise unintended causes. Any mismatch between soft/hard-float configuration and header inclusion causes illegal instructions or missing functionality.

## Test and Build Signals

Build signals are successful hard-float compilation with no soft-float fallback declarations. Runtime tests should set rounding modes, raise and clear each exception, save/restore environments, and check BSD exception enable helpers when visible.
