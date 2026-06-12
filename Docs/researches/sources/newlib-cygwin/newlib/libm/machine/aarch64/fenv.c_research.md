# Research: sources/newlib-cygwin/newlib/libm/machine/aarch64/fenv.c

## Purpose
Provides out-of-line AArch64 floating-point environment symbols whose inline bodies come from the machine fenv headers.

## Important APIs/Data Structures
Defines `__fenv_static`, includes `<fenv.h>` and `<machine/fenv-fp.h>`, and emits `extern inline` definitions for exception flags, rounding, environment save/restore/update, and exception enable/disable APIs.

## Control Flow
The file has no standalone algorithm; compilation materializes header-defined inline functions as external definitions.

## Dependencies
Depends on C99 inline semantics and `<machine/fenv-fp.h>` for the actual FPCR/FPSR operations. It explicitly rejects GNU inline semantics.

## Integration Points
Acts as the object-file anchor for AArch64 fenv symbols in the libm build.

## Risks
Wrong inline semantics can cause missing or duplicate symbols. Any mismatch with `fenv-fp.h` changes observable fenv behavior.

## Test/Build Signals
Build signal is successful compilation without the GNU-inline error. Runtime tests should cover rounding modes, exception flags, and environment save/restore.
