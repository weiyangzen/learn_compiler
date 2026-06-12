# Research: sources/llvm-project/offload/include/OffloadPolicy.h

## Purpose
This header defines how libomptarget decides whether target offload is disabled or mandatory based on OpenMP runtime settings and available devices.

## Important APIs and Data Structures
It defines `kmp_target_offload_kind_t` with `tgt_disabled`, `tgt_default`, and `tgt_mandatory`, plus `OffloadPolicy` with `OffloadPolicyKind { DISABLED, MANDATORY }`. Public APIs include `isOffloadDisabled()` and singleton `get(PluginManager &)`.

## Control Flow
The singleton constructor reads `__kmpc_get_target_offload()`. Explicit disabled/mandatory modes map directly. Default mode becomes mandatory when `PluginManager::getNumDevices()` is nonzero and disabled otherwise, with debug messages for the default decision.

## Dependencies
It depends on `PluginManager.h`, libomp's `__kmpc_get_target_offload`, and debug logging from `llvm::omp::target::debug`.

## Integration Points
Runtime entry points consult this policy to decide fallback behavior for target regions. It couples host OpenMP settings with discovered plugin devices.

## Risks
The policy singleton captures the decision once, so later device availability changes are not reflected. It currently has a TODO for OpenMP-specific checking and only models disabled versus mandatory internally.

## Test and Build Signals
Tests should cover `OMP_TARGET_OFFLOAD` modes and no-device/device-present scenarios. Debug output under `ODT_Init` can confirm default-policy decisions.
