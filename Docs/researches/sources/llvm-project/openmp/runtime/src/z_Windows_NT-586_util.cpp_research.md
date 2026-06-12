# Research: sources/llvm-project/openmp/runtime/src/z_Windows_NT-586_util.cpp

## Purpose
This file provides C++ fallback/platform utility routines for Windows-oriented x86, x86_64, ARM, AArch64, and ARM64EC builds. It mainly implements atomic read-modify-write helpers not supplied by assembly or intrinsics and supplies an MSVC AArch64 `__kmp_invoke_microtask` implementation.

## Important APIs/data structures
The exported helpers include `__kmp_test_then_or8`, `__kmp_test_then_and8`, `__kmp_test_then_or32`, `__kmp_test_then_and32`, `__kmp_test_then_add8`, `__kmp_test_then_add64` on IA-32, `__kmp_test_then_or64`, `__kmp_test_then_and64`, and conditionally `__kmp_invoke_microtask`. They operate on `kmp_int*`, `kmp_uint*`, `microtask_t`, runtime atomic macros such as `TCR_*`, `KMP_COMPARE_AND_STORE_REL*`, and `KMP_CPU_PAUSE`.

## Control flow
Each test-then helper reads the old value, computes the requested bitwise or arithmetic update, then loops with compare-and-store until it wins the race, pausing between failed attempts. The AArch64 MSVC microtask dispatcher sets the OMPT frame pointer when enabled, switches on `argc` for zero through six outlined arguments, uses stack allocation for arguments beyond register capacity, calls the outlined function, clears the OMPT frame pointer, and returns 1.

## Dependencies
The file includes `kmp.h` and depends on runtime atomic macros, compare-store helpers, OpenMP outlined microtask ABI, `alloca`, `memcpy`, and architecture/compiler feature macros. The comment notes that non-MSVC AArch64 gets the microtask implementation from `z_Linux_asm.S`.

## Integration points
These helpers fill gaps between architecture-specific assembly and shared runtime synchronization code. The microtask function integrates directly with the parallel-region launch path on MSVC AArch64. Atomic helpers are called by locks, barriers, task queues, and other shared runtime code that expects a previous-value return.

## Risks
CAS loops must preserve release semantics and correct type widths. The AArch64 microtask default case is sensitive to the platform calling convention and stack argument handling. Conditional compilation can easily leave a platform without either assembly or C++ definitions for required symbols.

## Test/build signals
Primary signals are Windows and ARM-family builds, plus parallel-region execution tests. Synchronization stress tests, OMPT-enabled runs, and any MSVC AArch64 libomp smoke test are important because they exercise the C++ microtask path rather than the assembly path.
