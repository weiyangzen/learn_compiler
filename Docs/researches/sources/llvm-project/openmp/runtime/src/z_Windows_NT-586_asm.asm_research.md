# Research: sources/llvm-project/openmp/runtime/src/z_Windows_NT-586_asm.asm

## Purpose
This MASM file implements low-level OpenMP runtime primitives for Windows IA-32 and Intel 64 builds where assembly is used for atomic operations, CPU instructions, floating-point control, and microtask invocation.

## Important APIs/data structures
Public symbols include `__kmp_x86_pause`, `__kmp_x86_cpuid`, `__kmp_test_then_add32`, `__kmp_test_then_add64`, compare-and-store variants for 8/16/32/64-bit values, fixed and real exchange helpers, x87 control/status helpers, and `__kmp_invoke_microtask`. The microtask ABI passes addresses of `gtid` and `tid` followed by variadic outlined OpenMP arguments from `p_argv`.

## Control flow
The atomic helpers use locked x86 instructions such as `xadd`, `cmpxchg`, and `xchg` to implement runtime synchronization contracts. The CPUID helper preserves register outputs into the runtime `kmp_cpuid` buffer. The IA-32 `__kmp_invoke_microtask` saves callee-saved registers, optionally records an OMPT exit frame, aligns the stack to 128 bytes, pushes `p_argv` entries in reverse, pushes `&tid` and `&gtid`, calls the outlined function pointer, restores the stack, and returns true. The x64 variant follows the Windows x64 calling convention, homes `gtid` and `tid`, aligns `rsp`, places initial arguments in registers, pushes remaining arguments, calls the microtask, and returns 1.

## Dependencies
The file depends on MASM syntax, Windows x86/x64 ABIs, preprocessor symbols such as `KMP_ARCH_X86`, `KMP_ARCH_X86_64`, and `OMPT_SUPPORT`, and C/C++ declarations in the runtime that expect these exact symbol names and calling conventions.

## Integration points
These routines satisfy external references from the Windows runtime C++ files and shared synchronization code. `__kmp_invoke_microtask` is central to executing compiler-generated outlined OpenMP regions. Atomic helpers integrate with locks, barriers, tasking, and reference-count paths that need stable instruction-level semantics.

## Risks
The primary risks are ABI drift, stack alignment mistakes, and mismatch between decorated symbol names and C declarations. Microtask argument handling is especially fragile because variadic arguments must match compiler-generated call frames. OMPT frame recording must be reset correctly or tooling can observe stale frame pointers. Assembly-only coverage may be missed on non-Windows CI.

## Test/build signals
Build success with MASM or compatible assemblers is the first signal. Runtime signals include OpenMP parallel region execution on Windows x86/x64, OMPT tests when enabled, and synchronization stress tests that rely on compare-and-swap and exchange helpers.
