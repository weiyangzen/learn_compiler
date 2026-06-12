# Research: sources/llvm-project/offload/plugins-nextgen/level_zero/dynamic_l0/level_zero/zes_api.h

## Purpose
This header is the local subset of Level Zero Sysman APIs needed by the Level Zero plugin. It focuses on memory-module enumeration and memory state queries.

## Important APIs/Data Structures
The file aliases `zes_driver_handle_t` and `zes_device_handle_t` to core Level Zero handles, declares opaque `zes_mem_handle_t`, defines `zes_structure_type_t`, `zes_mem_health_t`, and `zes_mem_state_t`, and declares `zesDeviceEnumMemoryModules` and `zesMemoryGetState`.

## Control Flow
There is no executable control flow. Runtime callers enumerate memory modules for a device with `zesDeviceEnumMemoryModules`, then query each module's health, free bytes, and total size via `zesMemoryGetState`.

## Dependencies
The header includes `level_zero/ze_api.h` for shared handle types, result type, export attributes, and calling convention macros. It also uses standard size and integer types.

## Integration Points
`L0DynWrapper.cpp` wraps the two Sysman functions declared here. The broader Level Zero plugin can use these declarations in dlopen mode without requiring full Sysman headers from the system install.

## Risks
As a subset header, ABI drift is the main risk. If plugin code starts using additional Sysman structs or functions, this file and the dynamic wrapper must be updated together. Sysman availability can vary by loader/device configuration, so callers should tolerate failures or absence at runtime.

## Test/Build Signals
Build success in dlopen mode validates basic declarations. Runtime debug logs from `L0DynWrapper.cpp` should show both Sysman symbols resolved. Device-info tests that report memory module state are the most direct signal that these declarations match the loader ABI.
