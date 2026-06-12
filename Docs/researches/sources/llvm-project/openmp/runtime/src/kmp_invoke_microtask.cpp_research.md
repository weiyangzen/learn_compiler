# Research: sources/llvm-project/openmp/runtime/src/kmp_invoke_microtask.cpp

## Purpose
Provides the generic C++ fallback implementation of `__kmp_invoke_microtask`, the runtime entry that calls compiler-outlined OpenMP microtasks with the expected `(gtid*, tid*, shared-arg...)` signature. It is only compiled for architectures that do not use specialized assembly or platform implementations.

## Important APIs/Data Structures
- `__kmp_invoke_microtask(microtask_t pkfn, int gtid, int tid, int argc, void *p_argv[] [, void **exit_frame_ptr])` is the exported dispatcher.
- `microtask_t0` through `microtask_t15` are concrete function pointer typedefs for exact argument counts.
- `microtask_t` comes from `kmp.h` and is cast back to an exact concrete signature before invocation.
- `OMPT_GET_FRAME_ADDRESS` is used under `OMPT_SUPPORT` to record the exit frame pointer.

## Control Flow
When compiled, the function first records the OMPT exit frame if OMPT is enabled. It then switches on `argc`. Cases 0 through 15 cast `pkfn` to the matching `microtask_tN` and call it with addresses of local `gtid` and `tid`, followed by the corresponding entries from `p_argv`. The default case writes an error to `stderr`, flushes, and exits with `-1`.

## Dependencies
- Includes `kmp.h` for architecture macros, `microtask_t`, OMPT support declarations, and runtime configuration.
- Uses C stdio and process termination functions available through the included runtime/platform headers.
- Conditional compilation excludes common architecture targets with their own invocation path, including x86, x86_64, MIC, AArch64, PPC64, RISC-V, LoongArch, Arm, VE, S390X, PPC XCOFF, and AArch64_32.

## Integration Points
- Called from the OpenMP fork/join execution path when worker threads enter outlined parallel regions.
- The exact signature handling is important for WebAssembly `call_indirect`, where indirect call signatures must match precisely.
- OMPT tooling observes the optional exit-frame pointer established here.

## Risks
- Only supports up to 15 outlined shared arguments; higher counts terminate the process.
- The dispatcher assumes `p_argv` has at least `argc` valid entries and that each outlined function really matches the cast signature.
- Passing `gtid` and `tid` by address uses local stack variables; callees must treat them as call-scoped inputs.
- Architecture macro coverage determines whether this fallback is compiled, so new targets need deliberate routing.

## Test/Build Signals
- Build coverage should include at least one fallback architecture or configuration to detect signature drift.
- Runtime signals include successful parallel-region execution with 0, 1, and multiple captured variables; OMPT builds should verify exit-frame propagation.
- Negative testing for `argc > 15` should observe the explicit stderr message and process exit.
