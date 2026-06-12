# Research: sources/uclibc-ng/libm/arc/get-rounding-mode.h

## Purpose
Defines an inline ARC helper for libm internals to query the current floating-point rounding mode cheaply.

## Important APIs/Data Structures
Provides `static inline int get_rounding_mode(void)`. On ARC builds with single- or double-precision FPU macros, it reads FPCR and extracts `__FPU_RND_SHIFT`/`__FPU_RND_MASK`; otherwise it returns `FE_TONEAREST`.

## Control Flow
The helper compiles to a register read and bit extraction when hardware FPU support is enabled. Without ARC FPU macros, it avoids register access and reports the default rounding mode.

## Dependencies
Depends on `<fenv.h>` and `<fpu_control.h>` for rounding constants and `_FPU_GETCW`.

## Integration Points
Included by `arc/fenv_private.h` so scoped rounding helpers can avoid saving/restoring state when the requested mode already matches the current mode.

## Risks
Compile-time FPU feature macros determine behavior; an incorrect toolchain definition can make libm assume `FE_TONEAREST` even when hardware state differs.

## Test/Build Signals
Build signals include successful inclusion from `fenv_private.h`. Runtime tests should compare `get_rounding_mode()` with `fegetround()` across all supported rounding modes on ARC FPU targets and verify default behavior on non-FPU builds.
