# Research: sources/newlib-cygwin/winsup/cygwin/include/machine/_threads.h

## Purpose
Defines C11 threads backing typedefs and initialization constants in terms of Cygwin pthread-compatible types.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs `once_flag`, `cnd_t`, `mtx_t`, `thrd_t`, `tss_t`; and macros/constants `ONCE_FLAG_INIT`, `TSS_DTOR_ITERATIONS`. The header role is machine-specific Newlib/Cygwin support include, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_MACHINE__THREADS_H_` guard; then imports `sys/types.h`, `sys/lock.h` before exposing local declarations; conditional blocks gate declarations on `_MACHINE__THREADS_H_`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `sys/types.h`, `sys/lock.h`; machine-level Newlib typedef and lock/cpuset support.

## Integration Points
Integrates pthread-compatible objects with POSIX threads, C11 threads, cancellation, synchronization, and thread-local storage consumers.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds; initializer and opaque-object size mismatches can corrupt synchronization state.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
