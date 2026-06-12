# Research: sources/llvm-project/offload/include/device.h

## Purpose
This header declares `DeviceTy`, the target-independent representation of one plugin-managed offload device.

## Important APIs and Data Structures
`DeviceTy` stores user device id, plugin pointer, plugin-local device id, protected offload-entry map, `MappingInfoTy`, and pending-image state. APIs cover initialization, binary loading, allocation/free, host-device transfers, device-device exchange, fences, mapping notifications, kernel launch, synchronization/query, device info, events, entry dumping, auto zero-copy, accessibility checks, and typed info queries.

## Control Flow
A device is constructed with plugin identity, initialized through `init`, loads images with `loadBinary`, serves memory and kernel operations by delegating to its plugin, and deinitializes privately during destruction. Mapping operations are mediated through the owned `MappingInfoTy`.

## Dependencies
It depends on `ExclusiveAccess.h`, `OffloadEntry.h`, `omptarget.h`, `rtl.h`, `OpenMP/Mapping.h`, LLVM containers, `GlobalHandler.h`, and `PluginInterface.h`.

## Integration Points
`PluginManager` owns `DeviceTy` instances. OpenMP target APIs use device lookup to allocate, transfer, launch, synchronize, and query plugin-backed devices.

## Risks
Device methods bridge target-independent semantics to plugin-specific behavior, so error-code consistency matters. Pending image state must be synchronized with library registration. Event and async operations depend on backend queue semantics.

## Test and Build Signals
Device discovery, binary loading, memory copy, event, kernel launch, device info, and shutdown tests are the core validation paths.
