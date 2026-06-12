# Research: sources/uclibc-ng/libm/aarch64/fenv_private.h

## Purpose
Provides optimized inline AArch64 fenv helpers for libm internals, avoiding full public fenv calls when math routines only need scoped rounding or exception handling changes.

## Important APIs/Data Structures
Defines helpers such as `libc_feholdexcept_aarch64`, `libc_fesetround_aarch64`, `libc_feholdexcept_setround_aarch64`, `libc_fetestexcept_aarch64`, `libc_fesetenv_aarch64`, `libc_feupdateenv_test_aarch64`, `libc_feholdsetround_aarch64`, and cleanup-context variants. It maps generic `libc_*` macros for double/float/long-double users and sets `HAVE_RM_CTX 1`.

## Control Flow
Helpers read FPCR/FPSR, store prior state in `fenv_t` or `struct rm_ctx`, clear exception flags, disable traps, set or restore rounding modes only when changed, merge exception flags on update, and optionally restore FPSR for no-exception scoped blocks.

## Dependencies
Depends on `<fenv.h>`, `<fpu_control.h>`, `__always_inline`, `unlikely`, architecture `fenv_t` fields `__fpcr`/`__fpsr`, and cleanup-context struct definitions supplied by including math code.

## Integration Points
Included by AArch64 fenv entry points and generic math code that uses `SET_RESTORE_ROUND*` style helpers. It specializes behavior that generic `libm/arc/fenv_private.h` implements more portably.

## Risks
Inline helpers directly manipulate FPCR/FPSR, so masking and restore order are critical. Context helpers store only the fields they later restore; misuse with uninitialized `struct rm_ctx` would corrupt floating-point state.

## Test/Build Signals
Build signals are successful inclusion in AArch64 libm sources and no missing `struct rm_ctx`/`unlikely` definitions in consumers. Runtime signals include scoped rounding restoration, exception preservation/discard behavior, and no unnecessary FPCR writes when the mode is already correct.
