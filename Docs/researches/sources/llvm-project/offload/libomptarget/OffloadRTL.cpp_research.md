# Research: sources/llvm-project/offload/libomptarget/OffloadRTL.cpp

## Purpose
This file owns process-level initialization and teardown of the libomptarget runtime.

## Important APIs/Data Structures
Global state includes `PluginMtx`, `RefCount`, `RTLAlive`, and `RTLOngoingSyncs`. Public functions are `initRuntime()` and `deinitRuntime()`. `checkRuntimeEnvironment()` warns for removed/deprecated environment variables.

## Control Flow
`initRuntime` locks, initializes profiling, checks environment, creates `PluginManager` if needed, increments the reference count, connects OMPT if enabled, initializes plugins, registers delayed libraries, and marks the RTL alive on the first reference. `deinitRuntime` locks, marks `RTLAlive` false for the final reference, waits for ongoing sync callbacks to drain, deinitializes and deletes the plugin manager, then decrements the count.

## Dependencies
It depends on OMPT callback connection, `PluginManager`, shared debug/profile helpers, atomics, mutexes, and thread sleep for waiting on active syncs.

## Integration Points
`interface.cpp` calls these functions from `__tgt_rtl_init`, `__tgt_rtl_deinit`, library registration, and unregistration. `OpenMP/API.cpp` checks `RTLAlive` and updates `RTLOngoingSyncs` in `__tgt_target_sync`.

## Risks
Teardown waits in 100 ms polling intervals for active syncs, so stuck sync paths can delay shutdown. Reference counting must stay balanced across library registration/unregistration. Environment validation is warning-only and currently focused on removed shared-memory configuration.

## Test/Build Signals
Tests should cover repeated init/deinit, delayed library registration, OMPT-enabled initialization, final-reference teardown, and concurrent `__tgt_target_sync` during shutdown.
