# Research: sources/llvm-project/openmp/runtime/src/z_Linux_asm.S

## Purpose

This file provides architecture-specific assembly helpers for the OpenMP runtime on Linux and several related object formats. Its main responsibilities are low-level atomic primitives on x86/x86_64, hardware timestamp helpers, `__kmp_invoke_microtask` implementations for many architectures, and the unnamed critical address used by GOMP compatibility.

## Important APIs and Data Structures

- Macro infrastructure defines symbol prefixes, local label spelling, alignment, debug metadata, CFI directives, CET `ENDBR`, and AArch64 GNU property notes for BTI/PAC.
- x86/x86_64 atomic helpers include `__kmp_test_then_add32`, `__kmp_test_then_add64`, fixed-width exchange helpers, compare-and-store helpers, compare-and-store-return helpers, and real32/real64 exchange helpers when `!KMP_ASM_INTRINS`.
- `__kmp_x86_pause` emits the x86 pause operation or MIC delay placeholder.
- `__kmp_hardware_timestamp` uses `rdtsc` on x86 and x86_64.
- `__kmp_bsr32` exposes bit-scan-reverse on x86_64.
- `__kmp_invoke_microtask` is implemented for IA-32, x86_64, AArch64/AArch64_32, ARM, PPC64, RISC-V 64, LoongArch64, VE, and s390x.
- `__kmp_unnamed_critical_addr` points to `.gomp_critical_user_` with pointer width and object metadata selected by architecture.

## Control Flow

The file is organized by architecture guards. First it defines assembler macros for the active target, including Darwin and Windows symbol variants where those object formats share this source. Optional data sections emit the GOMP unnamed critical pointer.

On x86 and x86_64, atomic helpers are straight-line wrappers around locked `xadd`, `xchg`, `cmpxchg`, and `cmpxchg8b` instructions. Boolean compare-and-store functions normalize the success flag to `0` or `1`, while `_ret` variants return the previous memory value in the architecture's normal return register.

Every `__kmp_invoke_microtask` variant follows the same semantic flow: save the frame and callee-saved registers required by the ABI, optionally record an OMPT exit frame, place `gtid` and `tid` on the stack so their addresses can be passed, marshal as many `p_argv[]` payload entries as fit in argument registers, copy overflow payload entries to the outgoing stack area in ABI order, call `pkfn`, optionally clear the OMPT exit frame, return integer `1`, and restore the caller state. The x86 and x86_64 variants additionally align the call stack to a 128-byte boundary before calling compiler-generated microtasks.

## Dependencies

The file includes `kmp_config.h` for all `KMP_ARCH_*`, `KMP_OS_*`, `KMP_MIC`, `KMP_ASM_INTRINS`, `KMP_GOMP_COMPAT`, and `OMPT_SUPPORT` decisions. It depends on GNU-style assembler syntax for most non-Darwin paths, AT&T syntax for x86, and target ABIs for register assignment, stack alignment, CFI, function descriptors, and object symbol typing.

## Integration Points

Runtime C/C++ code calls these helpers through declarations elsewhere in the OpenMP runtime. The microtask entry point is the bridge between the runtime scheduler and compiler-generated outlined OpenMP functions. Atomic helpers back low-level synchronization paths when compiler intrinsics are not used. Timestamp and bit-scan helpers support timing and runtime utility code. The unnamed critical address is shared with GNU OpenMP compatibility so unnamed critical constructs synchronize on one stable address.

## Risks

This file is highly ABI- and assembler-sensitive. A register, stack-offset, alignment, CFI, or symbol-type change can break only one target architecture and still compile elsewhere. `__kmp_invoke_microtask` must preserve exact argument ordering for variable argument counts, especially around the register-to-stack boundary. OMPT frame handling must match runtime expectations and differs by architecture. Some comments mention Linux while the macro layer also supports Darwin, Windows ARM64, and OpenBSD branches, increasing the chance of accidental cross-platform regressions.

## Test and Build Signals

Build signals should include assembly compilation for each enabled architecture family, plus `KMP_ASM_INTRINS` on/off for x86 paths and `KMP_GOMP_COMPAT` on/off for unnamed critical data. Runtime tests should execute OpenMP parallel regions whose outlined functions take zero, boundary-count, and overflow argument counts, with OMPT enabled and disabled. Atomic helper tests should compare return values and memory effects for each width. Timestamp and `__kmp_bsr32` smoke tests catch obvious instruction or calling-convention breakage on x86/x86_64.
