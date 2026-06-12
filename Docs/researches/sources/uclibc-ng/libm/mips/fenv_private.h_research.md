# Research: sources/uclibc-ng/libm/mips/fenv_private.h

## Purpose
This `MIPS` private fenv header provides inline fast paths used internally by libm when temporarily changing rounding modes or exception masks.

## Important APIs/Data Structures
Includes: `fenv.h`, `fenv_libc.h`, `fpu_control.h. Defines/macros: MIPS_FENV_PRIVATE_H`, `_FPU_MASK_ALL`, `libc_feholdexcept`, `libc_feholdexceptf`, `libc_feholdexceptl`, `libc_fesetround`, `libc_fesetroundf`, `libc_fesetroundl`, `libc_feholdexcept_setround`, `libc_feholdexcept_setroundf`, `libc_feholdexcept_setroundl`, `libc_feholdsetround`, `libc_feholdsetroundf`, `libc_feholdsetroundl`, `libc_fesetenv`, `libc_fesetenvf`, `libc_fesetenvl`, `libc_feupdateenv_test`, `libc_feupdateenv_testf`, `libc_feupdateenv_testl. Extern declarations: none found in this file. Notable implementation terms: _FPU_GETCW`, `_FPU_SETCW`, `FE_ALL_EXCEPT`, `fenv_t`, `_FPU_RC_MASK`.

## Control Flow
The inline helpers read the architecture floating-point control word, save it into `fenv_t` or an `rm_ctx`, clear or set exception and rounding fields, and restore or update the environment on exit. Context variants avoid register writes when no state change was needed.

## Dependencies
This header depends on included public or internal headers (`fenv.h`, `fenv_libc.h`, `fpu_control.h`) and on the architecture/compiler providing the register or inline-assembly features named by its macros. It is itself a dependency of neighboring libm C files rather than a linked object.

## Integration Points
Generic libm internals include this header to replace generic `feholdexcept`, `fesetround`, `feupdateenv`, `and fetestexcept` calls with direct register operations for this architecture.

## Risks
Register bit masks must match the public `<fenv.h>` encoding and the architecture control register. A stale mask silently corrupts rounding, exception flags, or trap enables around math kernels.

## Test/Build Signals
Build signals include successful compilation of every including libm translation unit under the relevant architecture. Runtime signals come from libm/fenv tests that verify exception flags, rounding mode changes, NaN/Inf classification, and preservation/restoration of floating-point environments.
