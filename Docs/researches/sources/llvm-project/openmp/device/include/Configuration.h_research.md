# Research: sources/llvm-project/openmp/device/include/Configuration.h

## Purpose
This header declares query functions for the OpenMP device runtime's constant device and launch configuration environment.

## Important APIs/Data Structures
The `ompx::config` namespace exposes device counts, current device number, debug kind, oversubscription assumptions, dynamic memory size, clock frequency, indirect call table pointer/size, hardware parallelism, and booleans for debug mode, thread-state use, and nested-parallelism use.

## Control Flow
The header is declarative. Implementation in `Configuration.cpp` reads weak runtime constants and `DeviceEnvironmentTy`/kernel environment state.

## Dependencies
It includes `Shared/Environment.h` and `DeviceTypes.h`, so it depends on shared host/device environment layout definitions and debug kind enums.

## Integration Points
Runtime modules use these functions to adapt behavior: state allocation honors thread-state and nested-parallelism flags, misc timing uses clock frequency, and indirect call lookup uses the call table.

## Risks
The API assumes environment structures are initialized by compiler/runtime launch code. Missing or mismatched environment data can cause wrong device IDs, debug behavior, or indirect call resolution.

## Test/Build Signals
Compilation validates the declarations against shared environment headers. Runtime behavior is indirectly tested by device OpenMP execution, timing, nested parallelism, and offload debug paths.
