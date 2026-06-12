# Research: sources/llvm-project/offload/libomptarget/interface.cpp

## Purpose
This file implements the compiler-facing libomptarget ABI used by Clang-generated OpenMP target code. It covers runtime registration, target data begin/end/update entry points, target kernel launch, kernel-argument ABI upgrading, record/replay controls, mapper component helpers, info-level control, device-info printing, nowait query handling, and RPC callback registration.

## Important APIs/Data Structures
- `checkDevice` resolves default devices and decides whether to offload or fall back to host/disabled behavior.
- `__tgt_rtl_init`, `__tgt_rtl_deinit`, `__tgt_register_lib`, `__tgt_unregister_lib`, and `__tgt_init_all_rtls` manage runtime and image registration.
- Template `targetData<TargetAsyncInfoTy>` drives begin/end/update data regions for blocking and nowait async wrappers.
- `UpgradedArgBuffersTy` and `upgradeKernelArgs` normalize older `KernelArgsTy` ABI versions.
- Template `targetKernel<TargetAsyncInfoTy>` drives kernel execution for blocking and nowait launches.
- `__tgt_target_kernel`, `__tgt_activate_record_replay`, and `__tgt_target_kernel_replay` expose execution and replay ABI functions.
- Mapper helpers `__tgt_mapper_num_components` and `__tgt_push_mapper_component` support user-defined mappers.
- `__tgt_target_nowait_query` polls/synchronizes async handles with exponential backoff.
- `__tgt_register_rpc_callback` forwards RPC callbacks to initialized plugins.

## Control Flow
Library registration initializes the runtime, optionally delays registration through `PluginManager`, and registers the descriptor. Unregistration unregisters the descriptor and deinitializes the runtime. Target-data calls instantiate `targetData` with `AsyncInfoTy` for blocking or `TaskAsyncInfoWrapperTy` for nowait, run device checks, print arguments when requested, get the target device, create async state, establish OMPT scopes, call the selected target-data implementation, process deferred attach entries, synchronize, and report outcome.

Kernel launch calls `targetKernel`, checks device/offload policy, normalizes teams/thread defaults, upgrades old kernel argument layouts, excludes implicit dyn-ptr from user-facing argument printing, gets the device, creates async state and OMPT target scopes, calls the target execution helper, synchronizes, reports outcome, and returns OpenMP target status. Nowait launches use the task async wrapper. Nowait query validates the async handle, adapts between polling and blocking synchronization with thread-local exponential backoff, deletes completed handles, and leaves pending handles in place.

## Dependencies
The file depends on OMPT interface/callback headers, `OffloadPolicy`, `PluginManager`, `omptarget.h`, `private.h`, shared environment/profile utilities, exponential backoff utilities, LLVM OpenMP constants, and the global runtime objects from other files. It delegates core mapping/execution to functions declared in `private.h` and implemented outside this listed subset.

## Integration Points
This is the main ABI boundary between Clang output and the runtime. It connects runtime lifetime (`OffloadRTL.cpp`), plugin/image management (`PluginManager.cpp`), mapping/execution helpers, OMPT tooling, libomp task async handles, mapper infrastructure, record/replay, and plugin RPC callback support.

## Risks
`checkDevice` treats disabled offload and initial-device execution as non-offload paths; caller expectations depend on `handleTargetOutcome`. `targetKernel` asserts success after handling outcome, which can turn runtime failures into aborts in assert-enabled builds. ABI upgrading is delicate: version 3 inserts an implicit argument slot and older versions reconstruct missing fields. Nowait query requires a valid async handle from the OpenMP task; invalid use is fatal. Record/replay and mapper helper paths trust pointer-shaped runtime handles.

## Test/Build Signals
Tests should cover registration/unregistration refcounting, delayed registration, default-device resolution, zero-device mandatory offload handling, blocking and nowait data begin/end/update, deferred attach processing, old `KernelArgsTy` versions, multidimensional launch correction, no-wait async query completion and pending states, record/replay activation/replay, mapper component accumulation, info-level setting, device info printing, and RPC callback registration.
