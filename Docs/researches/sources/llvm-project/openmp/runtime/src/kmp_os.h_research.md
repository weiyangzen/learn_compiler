# Research: sources/llvm-project/openmp/runtime/src/kmp_os.h

## Purpose

`kmp_os.h` is the OpenMP runtime's low-level portability layer above `kmp_config.h` and platform detection. It defines compiler recognition, integer and pointer typedefs, formatting macros, cache-line and alignment utilities, memory fences, atomic primitive macros, thread-local/export/alias attributes, symbol lookup helpers, and several runtime feature switches. Higher-level runtime code uses it to write portable synchronization and ABI-sensitive code across Unix, Windows, many CPU architectures, and several compilers.

## Important APIs and Data Structures

- Compiler and mode macros: `KMP_COMPILER_ICC`, `KMP_COMPILER_GCC`, `KMP_COMPILER_CLANG`, `KMP_COMPILER_MSVC`, `KMP_COMPILER_ICX`, `KMP_OFF`, `KMP_ON`, and memory consistency model defaults.
- Feature detection macros: `KMP_AFFINITY_SUPPORTED`, `KMP_GROUP_AFFINITY`, `KMP_HAVE_SCHED_GETCPU`, `KMP_HAVE_QUAD`, `KMP_USE_X87CONTROL`, `KMP_HAVE_MWAIT`, `KMP_HAVE_UMWAIT`, `KMP_HAVE_TICK_TIME`, `KMP_USE_DYNAMIC_LOCK`, `KMP_USE_TSX`, and `KMP_USE_ADAPTIVE_LOCKS`.
- Runtime typedefs: fixed-width integer aliases (`kmp_int8` through `kmp_uint64`), pointer-sized types (`kmp_intptr_t`, `kmp_uintptr_t`), `kmp_size_t`, `kmp_real32`, `kmp_real64`, `_Quad`, and `kmp_int`/`kmp_uint` selected by `BUILD_I8`.
- Format macros: `KMP_INT32_SPEC`, `KMP_UINT32_SPEC`, `KMP_INT64_SPEC`, `KMP_UINT64_SPEC`, `KMP_SIZE_T_SPEC`, `KMP_INTPTR_SPEC`, and `KMP_UINTPTR_SPEC`.
- Variadic handling: `kmp_va_list`, `kmp_va_deref`, and `kmp_va_addr_of` adapt ABI differences where `va_list` needs pointer indirection.
- C++ helpers: `CCAST`, `RCAST`, `traits_t` specializations for debug-print type traits, and atomic helper templates `__kmp_atomic_compare_store`, `__kmp_atomic_compare_store_acq`, and `__kmp_atomic_compare_store_rel`.
- Alignment and attributes: `CACHE_LINE`, `INTERNODE_CACHE_LINE`, `KMP_ALIGN`, `KMP_ALIGN_CACHE`, `KMP_ALIGN_CACHE_INTERNODE`, `KMP_THREAD_LOCAL`, `KMP_ALIAS`, weak-attribute macros, `KMP_NORETURN`, fallthrough and target attributes.
- Atomic primitive macros: `KMP_TEST_THEN_*`, `KMP_COMPARE_AND_STORE_*`, `KMP_COMPARE_AND_STORE_RET*`, `KMP_XCHG_*`, and pointer compare-store helpers. Implementations route to Windows intrinsics, GCC/Clang `__sync`/`__atomic` builtins, or external assembly/C helper functions depending on platform.
- Fence and volatile-access macros: `KMP_MB`, `KMP_MFENCE`, `KMP_SFENCE`, `KMP_IMB`, `KMP_ST_REL*`, `KMP_LD_ACQ*`, `TCR_*`, `TCW_*`, `TCX_SYNC_*`, and pointer variants.
- Runtime call and dynamic-loader helpers: `microtask_t`, `KMP_DLSYM`, `KMP_DLSYM_NEXT`, and `KMP_BUILTIN_UNREACHABLE`.
- Warning and memory options: `kmp_warnings_level`, `KMP_USE_BGET`, and `USE_CMPXCHG_FIX`.

## Control Flow

The header is mostly preprocessor-controlled control flow. It first recognizes the active compiler and derives feature availability from `KMP_OS_*` and `KMP_ARCH_*` macros. It then selects OS-specific typedefs and pointer formatting behavior for Windows or Unix, followed by architecture-specific size and pointer-width decisions.

The synchronization section branches heavily. On Windows with intrinsic support, macros map to `Interlocked*` routines and, for AArch64/MSVC, acquire/release-specific intrinsics. On Unix or non-x86 architectures with intrinsic support, macros map to GCC/Clang atomic builtins, with MIPS using `__atomic` for several 64-bit operations. Fallback branches declare external helper routines and map macros to those helpers. Fence macros are selected by architecture, with stronger barriers on weakly ordered platforms and SSE2-aware x86 fence handling.

The final section opens back into C++-level helpers, includes `kmp_safe_c_api.h`, defines `std::atomic` convenience macros/templates, and selects dynamic symbol lookup behavior for Windows, WASI/Emscripten, and other platforms.

## Dependencies

`kmp_os.h` includes `kmp_config.h`, `<atomic>`, `<stdarg.h>`, `<stdlib.h>`, and `<string.h>`. On Windows it includes `<windows.h>` after defining `WIN32_NO_STATUS`. It includes `kmp_safe_c_api.h` near the end.

The header depends on platform macros defined before or through configuration, especially `KMP_OS_*`, `KMP_ARCH_*`, `KMP_ASM_INTRINS`, `KMP_MSVC_COMPAT`, `KMP_MIC`, `KMP_HAVE_ATTRIBUTE_*`, `KMP_STATS_ENABLED`, and related build flags. Some macros reference runtime globals/functions declared elsewhere, such as `__kmp_cpuinfo` and `__kmp_query_cpuid` for `KMP_MFENCE()`.

Non-WASI Unix symbol lookup assumes `dlsym`, `RTLD_DEFAULT`, and `RTLD_NEXT` are available through the broader translation unit include environment.

## Integration Points

This header is a foundation for most OpenMP runtime code. `kmp_lock.h` uses its integer typedefs, cache alignment, atomic helpers, architecture macros, fences, and dynamic-lock switches. Runtime scheduling, tasking, barrier, affinity, and memory-management code use the same atomic and volatile-access macros to keep synchronization semantics consistent.

The compiler/runtime ABI also depends on this file: Fortran name-style constants, line-ending selection, typedef sizes, pointer formatting strings, `microtask_t`, `_Quad` support, and thread-local/export attributes all shape how the runtime interfaces with compilers, generated OpenMP entry points, and user programs.

Dynamic loader helpers integrate runtime interposition and optional symbol discovery. The `KMP_DLSYM_NEXT` behavior is disabled for WASI/Emscripten, custom on Windows, and uses POSIX `dlsym` elsewhere.

## Risks

The largest risk is platform drift. A new OS, architecture, compiler, or compiler-version behavior can fail compilation through unknown-compiler/unknown-architecture paths or, worse, compile with subtly wrong typedefs, alignment, atomics, or format strings.

Atomic and memory-ordering macros are high risk because they abstract many different backends. Some macros document acquire/release names but map to stronger or generic operations on several platforms; changes must preserve all callers' synchronization assumptions. Weakly ordered architectures such as ARM, AArch64, PPC, MIPS, RISC-V, LoongArch, VE, S390X, and SPARC depend on correct fence selection.

Strict-aliasing and representation-sensitive exchange helpers for floating-point values require care. Several branches use casts or `memcpy` to reinterpret real values as integer atomics, and mistakes can introduce undefined behavior or wrong code generation.

Conditional feature switches affect broad runtime behavior. `KMP_USE_DYNAMIC_LOCK` is enabled here, and `KMP_USE_TSX`/`KMP_USE_ADAPTIVE_LOCKS` are derived from architecture/compiler conditions; changing those conditions changes lock ABI and dispatch behavior in `kmp_lock.h`.

## Test/Build Signals

Build coverage should include Windows/MSVC, Windows/clang-cl, Linux/GCC, Linux/Clang, Darwin, FreeBSD/NetBSD/OpenBSD/DragonFly, AIX, WASI/Emscripten, and representative architectures such as x86, x86_64, AArch64, ARM, PPC/PPC64, MIPS/MIPS64, RISC-V64, LoongArch64, S390X, SPARC, and wasm32.

Test signals include atomic operation unit/stress tests, lock and barrier stress tests on weakly ordered architectures, thread-local storage checks, dynamic symbol lookup behavior, page-size alignment helpers, Fortran and C OpenMP entry-point compatibility, and builds with feature flags toggled for stats, dynamic locks, TSX/adaptive locks, assembly intrinsics, and quad-precision support.
