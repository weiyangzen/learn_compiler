# Research: sources/llvm-project/offload/plugins-nextgen/level_zero/dynamic_l0/level_zero/ze_api.h

## Purpose
This header is a local subset of Intel Level Zero Core API v1.13 used by the dynamic Level Zero wrapper and plugin build when system headers are not used directly. It provides the opaque handles, enums, descriptors, structs, macros, and function prototypes required by the plugin.

## Important APIs/Data Structures
Important definitions include `ZE_MAKE_VERSION`, version constants through `ZE_API_VERSION_1_13`, `ZE_APICALL`, `ZE_APIEXPORT`, `ze_result_t`, `ze_structure_type_t`, opaque handle typedefs, command queue/list/event/kernel/memory enums, and descriptors such as `ze_context_desc_t`, `ze_device_properties_t`, `ze_command_queue_desc_t`, `ze_module_desc_t`, `ze_kernel_desc_t`, `ze_event_pool_desc_t`, and allocation descriptors. The prototype set covers initialization, driver/device queries, contexts, queues, command lists, memory operations, module creation/linking/global lookup, kernel setup, events, and fences.

## Control Flow
The header has no executable control flow. Its practical flow is structural: clients initialize descriptors with the correct `stype`, call `zeInit`, enumerate drivers/devices, create contexts, allocate memory, build modules, create kernels, append commands to command lists, and synchronize with events/fences.

## Dependencies
It depends only on C integer and size headers. `zes_api.h` includes this file for shared handle and export/calling-convention definitions. `L0DynWrapper.cpp` includes it so the wrapper can declare and forward the same API surface as the loader.

## Integration Points
This subset is selected by the CMake dlopen path through `${CMAKE_CURRENT_SOURCE_DIR}/dynamic_l0`. The Level Zero plugin headers include `level_zero/ze_api.h` and therefore can compile against either system Level Zero headers or this subset.

## Risks
Because this is a manually maintained subset, it can drift from the real Level Zero headers in enum values, struct layout, or prototype signatures. Any drift is ABI-sensitive because calls cross a dynamic-library boundary. The duplicate `ze_api_version_t` typedef is harmless in C but signals manual curation. New plugin calls must be added here and to `L0DynWrapper.cpp` together.

## Test/Build Signals
Compilation in dlopen mode validates that all plugin-used Level Zero names are declared. Runtime symbol resolution through `L0DynWrapper.cpp` validates that declared prototypes correspond to available loader symbols. ABI-sensitive tests should exercise descriptor initialization, module build, kernel launch, memory copy/fill, events, and allocation-property queries.
