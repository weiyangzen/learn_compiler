# Research: sources/llvm-project/openmp/runtime/src/kmp_atomic.h

## Purpose

`kmp_atomic.h` declares the OpenMP runtime entry points and support types used to implement compiler-lowered `atomic` constructs. It is a C ABI header wrapped in `extern "C"` for the generated `__kmpc_atomic_*` functions, plus C++/platform compatibility definitions for complex and quad-precision types. The file does not implement most atomic operations; it defines the callable surface, lock helpers, type ABI shims, and conditional prototypes that other runtime translation units provide.

## Important APIs/Data Structures

- `kmp_cmplx32`, `kmp_cmplx64`, `kmp_cmplx80`, and conditionally `kmp_cmplx128` abstract C99 complex types. On Windows C++ builds they are implemented as small `std::complex`-derived structs to avoid unsupported `_Complex` and ABI/alignment issues.
- `Quad_a4_t`, `Quad_a16_t`, `kmp_cmplx128_a4_t`, and `kmp_cmplx128_a16_t` are x86 quad and complex-quad ABI wrappers used when `KMP_ARCH_X86 && KMP_HAVE_QUAD`. They preserve old 4-byte and newer 16-byte argument alignment conventions.
- `QUAD_LEGACY` and `CPLX128_LEG` select the ABI type used by legacy quad entry points.
- `kmp_atomic_lock_t` aliases `kmp_queuing_lock_t`. Inline wrappers `__kmp_acquire_atomic_lock`, `__kmp_test_atomic_lock`, `__kmp_release_atomic_lock`, `__kmp_init_atomic_lock`, and `__kmp_destroy_atomic_lock` adapt queuing locks to atomic regions and emit OMPT mutex callbacks when enabled.
- Global lock declarations such as `__kmp_atomic_lock`, `__kmp_atomic_lock_4i`, `__kmp_atomic_lock_8r`, and `__kmp_atomic_lock_32c` partition lock-based atomic fallback paths by data size/type.
- The `__kmpc_atomic_*` declarations cover update, generic update, read, write, capture, reversed capture for non-commutative operations, swap/capture-write, mixed `_Quad` RHS operations, and OpenMP 5.1 compare-and-swap forms.

## Control Flow

This header is mostly declarative, so runtime control flow is expressed through API families rather than function bodies:

1. Compiler-generated code calls a type- and operation-specific `__kmpc_atomic_*` function with source location, global thread id, LHS address, RHS value, and sometimes a capture flag or output pointer.
2. Implementations can choose a native atomic path or a lock-backed path based on `__kmp_atomic_mode`, target support, data type, and ABI constraints.
3. Lock-backed paths acquire one of the declared `kmp_atomic_lock_t` locks through the inline wrapper. Those wrappers call the queuing-lock implementation and optionally report `ompt_mutex_atomic` acquire/acquired/released events.
4. Read/write/capture/CAS variants expose the OpenMP semantic variants that generated code needs, including old-value capture, new-value capture, comparison result capture, and reversed operand order for non-commutative operations.

## Dependencies

- Includes `kmp_lock.h` for queuing locks and lock APIs.
- Includes `kmp_os.h` for platform, architecture, alignment, type, and feature macros such as `KMP_OS_WINDOWS`, `KMP_ARCH_X86`, `KMP_HAVE_QUAD`, and `KMP_DO_ALIGN`.
- Includes `ompt-specific.h` when `OMPT_SUPPORT` is enabled, for OMPT callback state and callback dispatch.
- Uses C++ `<complex>` only for Windows C++ complex compatibility paths.
- Depends on runtime scalar typedefs such as `ident_t`, `kmp_int32`, `kmp_uint64`, `kmp_real32`, and `_Quad`, which are provided by the broader runtime headers included indirectly.

## Integration Points

- Frontends lower OpenMP `atomic` constructs to the `__kmpc_atomic_*` ABI declared here.
- The runtime atomic implementation files must define every declared function for the build's enabled type/architecture matrix.
- OMPT tooling observes lock-based atomic regions through the mutex callbacks emitted by the inline lock helpers.
- Architecture-specific ABI handling for `_Quad` and complex values must match both the compiler lowering and the implementation definitions, especially on x86 and Windows.
- Generic callbacks `__kmpc_atomic_1` through `__kmpc_atomic_32` accept user-supplied operation callbacks for less specialized atomic update paths.

## Risks

- The declaration matrix is large and highly conditional; mismatches between compiler lowering, declarations, and implementation definitions can cause link or ABI failures only on specific platforms.
- `_Quad` and complex alignment wrappers are fragile because x86 has both legacy and 16-byte-aligned forms.
- Windows complex return handling differs for at least complex4 reads and several capture/swap routines that use output pointers; generated code must match those signatures.
- OMPT callbacks in lock helpers rely on callback availability and must not perturb lock ordering or atomic progress.
- The header exposes lock-backed atomics, so contention, fairness, and deadlock behavior depend on correct queuing-lock usage in implementation files.

## Test/Build Signals

- A successful OpenMP runtime build is the first signal that conditional declarations match implementation objects for the selected platform and feature macros.
- Atomic runtime tests should cover integer, floating, complex, capture, reversed non-commutative operations, swap, and OpenMP 5.1 CAS lowering.
- Platform-sensitive tests are important for Windows complex ABI, x86 `_Quad` alignment, and builds with or without `KMP_HAVE_QUAD`.
- OMPT-enabled builds should validate that atomic lock paths emit mutex acquire/acquired/released events without changing atomic results.
- Because this file is a header, failures are likely to appear as compile errors, link errors, ABI/runtime misbehavior in compiler-generated tests, or OMPT callback mismatches rather than isolated unit-test failures in this file.
