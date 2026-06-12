# Research: sources/uclibc-ng/libm/sparc/fenv_private.h

## Purpose
- Defines SPARC-private inline helpers for saving, restoring, testing, updating, and temporarily changing the floating-point environment.
- It also advertises rounding-mode context support for libm kernels that need a scoped rounding environment.

## Important APIs/Data Structures
- Inline/helper symbols observed: `libc_feholdexcept`, `libc_fesetround`, `libc_feholdexcept_setround`, `libc_fetestexcept`, `libc_fesetenv`, `libc_feupdateenv_test`, `libc_feupdateenv`, `libc_feholdsetround`, `libc_feresetround`, `libc_feholdexcept_setround_sparc_ctx`, `libc_fesetenv_sparc_ctx`, `libc_feupdateenv_sparc_ctx`, `libc_feholdsetround_sparc_ctx`.
- Included headers: `<fenv.h>`, `<fpu_control.h>`.
- Important macros include: `HAVE_RM_CTX`, `SPARC_FENV_PRIVATE_H`, `__fenv_ldfsr`, `__fenv_stfsr`, `libc_feholdexcept`, `libc_feholdexcept_setround`, `libc_feholdexcept_setround_ctx`, `libc_feholdexcept_setroundf`, `libc_feholdexcept_setroundf_ctx`, `libc_feholdexcept_setroundl`, `libc_feholdexcept_setroundl_ctx`, `libc_feholdexceptf`, `libc_feholdexceptl`, `libc_feholdsetround`, `libc_feholdsetround_ctx`, `libc_feholdsetroundf`, `libc_feholdsetroundf_ctx`, `libc_feholdsetroundl`, `libc_feholdsetroundl_ctx`, `libc_feresetround`, `libc_feresetround_ctx`, `libc_feresetroundf`, `libc_feresetroundf_ctx`, `libc_feresetroundl`.

## Control Flow
- Each inline helper reads the FSR with `__fenv_stfsr`, modifies exception or rounding fields, and writes back with `__fenv_ldfsr` only when needed.
- Update helpers restore a saved environment and re-raise previously sticky exceptions through `feraiseexcept`.
- Context helpers store whether the environment was actually changed so callers can avoid unnecessary restoration work.

## Dependencies
- Depends on SPARC register layout and compiler support for the inline assembly constraints used here.
- Included by SPARC fenv implementation files and, for barriers, by math code that needs strict floating-point side effects.

## Integration Points
- Provides the private layer that lets public fenv functions remain small and consistent across SPARC files.
- The macros and inline helpers must match `<fenv.h>` bit definitions used by callers and tests.

## Risks
- Incorrect bit-position constants can break every SPARC fenv function at once.
- Compiler or assembler constraint changes can alter whether the intended hardware register is read or written.
- Barrier helpers are subtle because removing or weakening them can pass numerical tests while losing required exception behavior.

## Test/Build Signals
- Build participation is through the uClibc libm source lists and architecture `Makefile.arch` filters; successful compilation depends on the target ABI headers selected by the top-level build.
- Configuration-sensitive branches should be checked under the relevant `__UCLIBC_*`, long-double, and fenv options.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
