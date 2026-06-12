# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/kvx/unwind-forcedunwind.c

## Purpose
This KVX-specific unwind file lazily loads SJLJ libgcc unwind routines needed by pthread cancellation. It extends the generic libgcc loader with forced-unwind, CFA, and SJLJ register/unregister entry points.

## Important APIs/Data Structures
- Functions: `pthread_cancel_init`, `__unwind_freeres`, optional `_Unwind_Resume`, `__gcc_personality_v0`, `_Unwind_ForcedUnwind`, `_Unwind_GetCFA`, `_Unwind_SjLj_Register`, and `_Unwind_SjLj_Unregister`.
- Cached state: `libgcc_s_handle`, `__libgcc_s_resume`, `libgcc_s_personality`, `libgcc_s_forcedunwind`, `libgcc_s_getcfa`, and SJLJ register/unregister pointers.
- Uses `PERSONALITY_PROTO` and `PERSONALITY_ARGS` from `unwind-resume.h`.

## Control Flow
- `pthread_cancel_init` exits early if `libgcc_s_handle` is already set, otherwise opens `LIBGCC_S_SO` and resolves all required SJLJ unwind symbols.
- It aborts if any required symbol or `ARCH_CANCEL_INIT` hook fails.
- It writes the individual function pointers, executes an atomic write barrier, then publishes `libgcc_s_handle` last.
- Wrapper functions lazily call `pthread_cancel_init` and then forward to the resolved libgcc routines.

## Dependencies
- Depends on `dlfcn.h`, `unwind.h`, `pthreadP.h`, `sysdep.h`, `libgcc_s.h`, and `unwind-resume.h`.
- Requires SJLJ libgcc symbols such as `_Unwind_SjLj_Resume`, `_Unwind_SjLj_ForcedUnwind`, and `__gcc_personality_sj0`.

## Integration Points
- Selected by `kvx/Makefile.arch` through `libc_arch_a_CSRC = unwind-forcedunwind.c libc-tls.c` with exception/unwind compiler flags.
- Provides cancellation unwind hooks normally supplied by generic pthread unwind code on other architectures.

## Risks
- Publishing `libgcc_s_handle` before all pointers are initialized would race callers; the file explicitly avoids that with a barrier.
- Missing SJLJ symbols abort the process when cancellation support is first used.
- KVX-specific unwind ABI must match the libgcc build exactly.

## Test/Build Signals
- Build KVX with `-fexceptions -fasynchronous-unwind-tables` as specified by the makefile.
- Runtime tests should exercise pthread cancellation, forced unwind, and SJLJ registration paths.
