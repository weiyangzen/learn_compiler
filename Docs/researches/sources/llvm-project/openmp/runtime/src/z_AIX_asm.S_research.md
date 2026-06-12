# Research: sources/llvm-project/openmp/runtime/src/z_AIX_asm.S

## Purpose

This file provides AIX Power assembly support for the OpenMP runtime's microtask invocation path and the GNU OpenMP unnamed critical symbol. It is compiled only when `KMP_OS_AIX` is true and has separate XCOFF implementations for 64-bit and 32-bit Power.

## Important APIs and Data Structures

- `__kmp_invoke_microtask` is the exported entry point. It calls a microtask function pointer with `&gtid`, `&tid`, and the variable argument payload from `p_argv[]`, then returns `1`.
- The incoming arguments are `pkfn`, `gtid`, `tid`, `argc`, `p_argv`, and optionally `exit_frame_ptr` when `OMPT_SUPPORT` is enabled.
- XCOFF function descriptors are emitted through `__kmp_invoke_microtask[DS]`, pointing at `.__kmp_invoke_microtask`, the TOC, and an environment pointer.
- `.gomp_critical_user_` and `__kmp_unnamed_critical_addr[RW]` provide the unnamed critical address used for GNU OpenMP compatibility.

## Control Flow

Both 64-bit and 32-bit implementations save the link register and a frame register, compute a dynamic stack frame large enough for local saves and the microtask argument save area, align the stack to 16 bytes, and optionally store the current frame into `*exit_frame_ptr` for OMPT. They save `gtid` and `tid` on the caller's original stack area so their addresses can be passed to the microtask.

The first six payload entries from `p_argv` are moved into argument registers after `&gtid` and `&tid`. If `argc` exceeds six, the remaining payload entries are copied to the outgoing parameter save area with a counted loop. The code then saves the TOC pointer, loads the real function address, TOC, and environment pointer from the XCOFF function descriptor, branches through CTR, restores the TOC, clears the OMPT exit frame pointer when enabled, returns `1`, and restores all saved state.

## Dependencies

The file includes `kmp_config.h` and depends on `KMP_OS_AIX`, `KMP_ARCH_PPC64_XCOFF`, and `OMPT_SUPPORT`. It assumes AIX XCOFF ABI conventions, including function descriptors, TOC handling, traceback table emission, linkage areas, and 16-byte stack alignment.

## Integration Points

`__kmp_invoke_microtask` is called by the OpenMP runtime when dispatching compiler-generated outlined parallel regions on AIX. The exact calling sequence must match the C prototype documented in the comments and the expectations of compiler-generated microtasks. The unnamed critical address integrates with GOMP compatibility code that needs a stable address for unnamed critical sections.

## Risks

The implementation is ABI-sensitive. Incorrect stack-size arithmetic, TOC restore, or function-descriptor loading would break calls only on AIX Power targets. OMPT support depends on preserving `r30` and clearing `*exit_frame_ptr` consistently. The 32-bit and 64-bit branches are similar but use different word sizes and offsets; fixes must be applied carefully to both when relevant.

## Test and Build Signals

The strongest signal is an AIX build for both `KMP_ARCH_PPC64_XCOFF` and 32-bit XCOFF configurations. Runtime tests should execute parallel regions with zero, one, six, and more than six outlined-function arguments, with and without OMPT, and verify that `gtid`/`tid` addresses and extra arguments arrive intact. GOMP compatibility tests should confirm unnamed critical sections share the emitted common-block address.
