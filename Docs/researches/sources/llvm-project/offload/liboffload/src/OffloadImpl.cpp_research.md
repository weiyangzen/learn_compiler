# Research: sources/llvm-project/offload/liboffload/src/OffloadImpl.cpp

## Purpose
This file implements the new LLVM Offload API on top of nextgen omptarget plugin interfaces. It owns liboffload context initialization, platform/device/program/symbol/queue/event handles, memory tracking, transfers, kernel launch, and typed info queries.

## Important APIs/Data Structures
Key handle implementations are `ol_platform_impl_t`, `ol_device_impl_t`, `ol_queue_impl_t`, `ol_event_impl_t`, `ol_program_impl_t`, and `ol_symbol_impl_t`. `OffloadContext` stores tracing/validation flags, platforms, refcount, and allocation metadata (`AllocInfoMap` plus sorted `AllocBases`). Public implementation entry points include `olInit_impl`, `olShutDown_impl`, `olIterateDevices_impl`, memory APIs, queue/event APIs, program/symbol APIs, and kernel launch/occupancy APIs.

## Control Flow
Initialization creates requested plugin instances from `Shared/Targets.def`, eagerly initializes plugins/devices, and publishes the context only after setup. Shutdown reference-counts users, drains devices, deinitializes plugins, and clears the context. Device/platform info queries use `InfoWriter`. Memory allocation retries until it can register a non-overlapping address range. Queues wrap `__tgt_async_info`, reuse completed outstanding queues, and either synchronize or retain pending async info on destroy. Programs load binaries through the device plugin. Symbol lookup lazily constructs kernels or global metadata and caches handles inside the program. Kernel launch validates queue/device and symbol kind, converts launch-size/properties into `KernelArgsTy`, and calls `GenericKernelTy::launch`.

## Dependencies
The file depends on generated `OffloadAPI.h` and print helpers, `PluginManager.h`, plugin `GenericPluginTy`/`GenericDeviceTy`, `InfoTreeNode`, LLVM errors and formatting, and `Shared/Targets.def`.

## Integration Points
`OffloadLib.cpp` exposes generated C ABI wrappers that call these `_impl` functions. The liboffload CMake target links the plugin implementations this file instantiates. The file reuses libomptarget plugin abstractions but keeps separate liboffload handle ownership and error conversion.

## Risks
`olInit_impl` stores `NewContext` even if `initPlugins` returns an error, so callers must understand partial-initialization behavior. Queue/event lifetimes are subtle because events may outlive queues and queue pointers in events are documented as unsafe except for info. Allocation overlap handling relies on pointer ordering across backend allocations. Cross-device copy fallback allocates host memory and performs synchronous staging. Kernel argument handling sets `IsCUDA`, so ABI assumptions matter.

## Test/Build Signals
Build requires generated declarations, plugin error codes, and every configured plugin factory symbol. Tests should cover init/shutdown refcounts, platform filtering, device info type conversion, allocation overlap bookkeeping, queue reuse/destroy, event timing validation, host/device and device/device copies, program load/unload, symbol lookup caching, wrong symbol kinds, and cooperative launch properties.
