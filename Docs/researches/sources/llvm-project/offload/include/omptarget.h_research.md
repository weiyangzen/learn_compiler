# Research: sources/llvm-project/offload/include/omptarget.h

## Purpose
This is the main target-independent OpenMP offload runtime interface consumed by compiler-generated code, OpenMP target APIs, and plugins.

## Important APIs and Data Structures
It defines success/failure constants, target return values, map type flags, declare-target flags, allocation kinds, `AsyncInfoTy`, `TaskAsyncInfoWrapperTy`, `__tgt_target_non_contig`, public `omp_target_*` APIs, LLVM extension allocation APIs, registration APIs, target data APIs, kernel launch/replay APIs, info/device APIs, and RPC callback registration.

## Control Flow
`AsyncInfoTy` owns a `__tgt_async_info`, synchronizes on destruction, tracks temporary buffer locations, and runs post-processing after successful synchronization. `TaskAsyncInfoWrapperTy` either uses a local blocking async object or stores a non-blocking async handle in the current OpenMP task when task-team conditions allow. The C APIs form the runtime entry flow for data begin/update/end and target kernel execution.

## Dependencies
It depends on `Shared/APITypes.h`, `Shared/Environment.h`, `Shared/SourceInfo.h`, `OpenMP/InternalTypes.h`, C++ containers/functions/type traits, and LLVM `SmallVector`.

## Integration Points
Clang-generated target code calls `__tgt_*` functions declared here. Host OpenMP APIs, libomp tasking, `DeviceTy`, mapping code, plugin interfaces, and record/replay all converge on these declarations.

## Risks
This is ABI-critical. Map flag values, struct layouts, and function signatures must remain compatible with compiler output and runtime implementations. Async task handles require strict cleanup through `__tgt_target_nowait_query`.

## Test and Build Signals
Nearly all OpenMP offload tests exercise this header indirectly. Specific signals include target data tests, nowait/dependency tests, allocation API tests, kernel replay tests, and device info tests.
