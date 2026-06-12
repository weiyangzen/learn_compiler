# Research: sources/llvm-project/offload/plugins-nextgen/common/include/GlobalHandler.h

## Purpose
`GlobalHandler.h` defines target-independent abstractions for finding, reading, and writing offload globals in device images and loaded devices. It also declares support for extracting GPU profiling data sections from device images.

## Important APIs/Data Structures
- `GlobalTy` stores a symbol name, byte size, and host or device pointer.
- `StaticGlobalTy<Ty>` owns typed host storage for a global and exposes it through the `GlobalTy` interface.
- `GenericGlobalHandlerTy` provides common ELF-image lookup, image reads, host-device global copies, symbol presence checks, and profiling-global extraction.
- `getGlobalMetadataFromDevice(GenericDeviceTy &, DeviceImageTy &, GlobalTy &)` is pure virtual and must be implemented by target plugins.
- `GPUProfGlobals` stores profile names, counters, data sections, device counter delta, target triple, and raw profile version, with `dump`, `write`, and `empty` operations.
- `__llvm_profile_data`, `__llvm_profile_gpu_sections`, and weak `__llvm_write_custom_profile` mirror LLVM instrumentation profile layouts and writer integration.

## Control Flow
Callers construct a `GlobalTy` with the expected name and optional size/pointer. For image-only queries, the common handler parses the device image as an ELF object, finds a symbol, validates or fills the size, and can copy initial bytes from the image into host storage. For loaded-device queries, the target-specific override resolves the device address and size. The common `readGlobalFromDevice` and `writeGlobalToDevice` wrappers then call shared movement helpers that use `GenericDeviceTy` memory-copy operations in the requested direction.

Profiling extraction iterates image symbols looking for LLVM profiling sections, stores their contents into `GPUProfGlobals`, adjusts counter references using the device counter delta, and can write the resulting profile via the weak custom profile hook.

## Dependencies
- LLVM object support, especially `llvm::object::ObjectFile` and ELF object handling.
- LLVM profile data definitions from `llvm/ProfileData/InstrProf.h` and `InstrProfData.inc`.
- Generic plugin/device/image types from `PluginInterface.h` through forward declarations and implementation sources.
- Shared debug and utility helpers plus `omptarget.h`.

## Integration Points
- Target plugins derive from `GenericGlobalHandlerTy` to resolve loaded-device symbol metadata, as the AMDGPU plugin does with HSA executable symbols.
- Generic plugin code can use this interface for OpenMP globals, environment globals, constructors/destructors discovery, and device-side profile harvesting.
- `StaticGlobalTy` is a convenient bridge for runtime-owned control globals whose storage lives on the host but must be mirrored to device images.

## Risks
- Size validation is central: stale or incorrect expected sizes will reject otherwise present symbols or hide ABI drift.
- `GlobalTy` stores a private `std::string` name and raw pointer; callers must ensure pointed-to host storage outlives transfer operations.
- The common handler assumes images are parseable ELF objects; non-ELF or malformed images surface as LLVM errors.
- Profile extraction depends on LLVM instrumentation section naming/layout and on optional availability of `__llvm_write_custom_profile`.

## Test/Build Signals
- Build requires LLVM object and profile-data headers plus generated plugin/common definitions.
- Tests should cover symbol-present checks, missing symbols, size mismatch errors, image reads, device metadata overrides, and both read/write copy directions.
- Profiling tests should use GPU images containing LLVM profile sections and verify `GPUProfGlobals::write` output.
