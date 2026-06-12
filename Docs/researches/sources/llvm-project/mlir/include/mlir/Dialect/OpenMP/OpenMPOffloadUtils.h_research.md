# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPOffloadUtils.h

## Purpose

`OpenMPOffloadUtils.h` provides shared C++ helpers for setting and reading OpenMP offload-related module attributes. It is intended for frontend users such as Flang and Clang CIR that need consistent OpenMP module metadata.

## Important APIs and Data Structures

- `OffloadModuleOpts` stores frontend-provided offload configuration: target debug kind, team/thread oversubscription assumptions, thread-state and nested-parallelism assumptions, target-device/GPU flags, forced unified shared memory, OpenMP version, host IR file path, target triples, and GPU library disabling.
- `setOffloadModuleInterfaceAttributes(ModuleOp, OffloadModuleOpts)` writes offload metadata through `OffloadModuleInterface`.
- `setOpenMPVersionAttribute(ModuleOp, int64_t)` writes an `omp.version` `VersionAttr`.
- `getOpenMPVersionAttribute(ModuleOp, int64_t fallback)` reads `omp.version` or returns the fallback.

## Control Flow

`setOffloadModuleInterfaceAttributes` first dyn-casts the module operation to `OffloadModuleInterface`. If the interface is available, it sets target-device and GPU flags, optionally sets `requires(unified_shared_memory)`, writes flags and host IR path only for target-device modules, normalizes target triples, and stores them through the interface. Version helpers directly set or read the `omp.version` attribute.

## Dependencies

The header depends on OpenMP interfaces and attributes, MLIR `ModuleOp`, LLVM `SmallVector`, LLVM target `Triple`, and standard integer/string/vector support.

## Integration Points

Frontends call these helpers while creating MLIR modules for host or device OpenMP compilation. The helpers centralize attribute spelling and interface usage so lowerings can later query module flags, target triples, GPU mode, USM requirements, and OpenMP version consistently.

## Risks

The helpers silently do nothing if the module does not implement `OffloadModuleInterface`, which can hide missing model registration. Attribute writes are conditional on `OpenMPIsTargetDevice`, so host/device module setup must pass the correct option. Version defaults differ between `OffloadModuleOpts` (`31`) and the read helper fallback argument (`-1`), so callers must choose fallback behavior deliberately.

## Test and Build Signals

Build signals are successful compilation in frontend and dialect users. Test signals include module attribute checks after frontend lowering, normalized target triple values, correct target-device-only flag emission, USM `requires` propagation, and `omp.version` read/write round trips.
