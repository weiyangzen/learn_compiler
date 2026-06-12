# Research: sources/llvm-project/offload/include/PluginManager.h

## Purpose
This header declares `PluginManager`, the central runtime object that loads plugins, initializes devices, registers offload images, and tracks translation tables.

## Important APIs and Data Structures
Important members include plugin and device containers, `HostEntriesBeginToTransTable`, `HostPtrToTableMap`, `InteropTbl`, `RequirementCollection`, delayed binary descriptors, used image set, legacy upgrade storage, and protected device access. Public APIs include `init`, `deinit`, `registerLib`, `unregisterLib`, `getDevice`, `deviceImages`, `initializePlugin`, `initializeDevice`, `initializeAllDevices`, and requirement accessors.

## Control Flow
The manager initializes plugins/devices, delays library registration until RTLs are loaded, upgrades legacy descriptors when needed, registers images, and exposes devices through exclusive accessors. `registerDelayedLibraries()` flips the load state and replays pending `__tgt_register_lib` calls.

## Dependencies
It depends on `PluginInterface.h`, `DeviceImage.h`, `ExclusiveAccess.h`, `Shared/APITypes.h`, `Shared/Requirements.h`, `device.h`, LLVM containers/dynamic library/error support, and `OpenMP/InteropAPI.h`.

## Integration Points
Global runtime functions `initRuntime`, `deinitRuntime`, `__tgt_register_lib`, and device lookup paths operate through the global `PM`. Plugins provide `GenericPluginTy`, while devices expose `DeviceTy`.

## Risks
This is a global lifecycle and concurrency hub. Incorrect locking of translation maps, devices, or delayed registration can break image registration or shutdown. Legacy descriptor upgrade storage must outlive uses of upgraded entries/images.

## Test and Build Signals
Registration/unregistration tests, multi-plugin initialization, `omp_get_num_devices`, image loading, interop cleanup, and shutdown tests are the primary validation signals.
