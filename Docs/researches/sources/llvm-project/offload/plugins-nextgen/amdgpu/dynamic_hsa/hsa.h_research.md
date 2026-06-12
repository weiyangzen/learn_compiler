# Research: sources/llvm-project/offload/plugins-nextgen/amdgpu/dynamic_hsa/hsa.h

## Purpose
This header declares the subset of the HSA runtime API used by the AMDGPU plugin when building with the dynamic HSA shim. It is not a full ROCm HSA header; it mirrors only the types, enums, packets, and functions needed by the plugin and `hsa.cpp`.

The header enables the plugin to compile without requiring the system HSA development package at build time.

## Important APIs and Data Structures
Core status and initialization APIs:

- `hsa_status_t`, including success, generic error, invalid code object, invalid symbol, not initialized, and exception statuses.
- `hsa_status_string()`, `hsa_init()`, and `hsa_shut_down()`.

Agent, ISA, and system inspection types:

- Handle structs such as `hsa_agent_t`, `hsa_isa_t`, `hsa_region_t`, `hsa_loaded_code_object_t`, and `hsa_code_object_reader_t`.
- Enums such as `hsa_device_type_t`, `hsa_agent_info_t`, `hsa_system_info_t`, `hsa_agent_feature_t`, `hsa_isa_info_t`, `hsa_machine_model_t`, and `hsa_access_permission_t`.
- Iteration APIs `hsa_iterate_agents()` and `hsa_agent_iterate_isas()`.

Signal and queue APIs:

- `hsa_signal_t`, `hsa_signal_value_t`, signal create/destroy/store/load/wait/subtract functions, and wait/condition enums.
- `hsa_queue_t`, queue type/feature enums, `hsa_queue_create()`, `hsa_queue_destroy()`, read-index load, and write-index add.

Dispatch packet structures:

- `hsa_kernel_dispatch_packet_t` for kernel dispatch.
- `hsa_barrier_and_packet_t` for barrier packets.
- Packet header, fence, and setup enums.

Executable and code-object APIs:

- `hsa_executable_t`, `hsa_executable_symbol_t`, `hsa_code_object_t`, executable state/profile/symbol info enums, and symbol kind/default rounding enums.
- Executable creation, destruction, freeze, validation, symbol query, iteration, name lookup, code object deserialize/load/destroy, and newer reader/load-agent-code-object functions.

Memory API:

- `hsa_memory_copy()` for synchronous memory copies.

The header detects large-model builds with `HSA_LARGE_MODEL` for 64-bit pointer and signal layouts.

## Control Flow
The header contains declarations only. Its conditional layout logic controls ABI shape:

- It defines `HSA_LARGE_MODEL` for LP64 or x64 builds.
- Struct fields such as `hsa_queue_t::base_address` and `hsa_kernel_dispatch_packet_t::kernarg_address` vary by large model and endian macros to match HSA ABI layout.
- C linkage is applied when included from C++.

Actual function dispatch is supplied by either the dynamic wrappers in `hsa.cpp` or the real HSA library in direct-link builds.

## Dependencies
The header depends only on standard integer and size headers: `<stddef.h>` and `<stdint.h>`.

It is paired with `hsa_ext_amd.h`, which includes this file and adds AMD-specific extensions. It is also paired with `hsa.cpp`, whose `DLWRAP` list must match the functions declared here and used by the plugin.

## Integration Points
The AMDGPU plugin includes this header in dynamic HSA mode to compile calls to HSA APIs without system headers.

`hsa.cpp` includes this header to type its wrapper definitions and to return `hsa_status_t` from the shimmed `hsa_init()`.

The ABI-level packet structs integrate with queue dispatch code in the plugin: field order and width must match the real HSA runtime's expectations for dispatch and barrier packets.

The code-object declarations integrate with AMDGPU kernel image loading and symbol lookup.

## Risks
Because this is a partial mirror of an external ABI, layout drift is the primary risk. Incorrect enum values, struct field ordering, signal value size, or pointer layout can cause runtime failures that are not visible at compile time.

The header intentionally omits unused HSA APIs. If the plugin starts using additional APIs, the header and `hsa.cpp` wrapper list must both be updated.

Endian and large-model conditional fields must match the platform where the real HSA runtime is loaded. Unsupported or uncommon ABI combinations may be fragile.

Function prototypes must exactly match the real HSA signatures. Mismatches can produce undefined behavior through the dynamic wrapper even when symbol names resolve.

## Test and Build Signals
Build signals include successful compilation of the AMDGPU dynamic-HSA plugin without ROCm HSA development headers.

Runtime signals should include successful calls to:

- HSA initialization/shutdown and status-string lookup.
- Agent and ISA enumeration.
- Queue creation and packet submission.
- Signal creation, waiting, loading, storing, and destruction.
- Executable/code-object creation, loading, freezing, symbol lookup, and destruction.
- Memory copy operations.

ABI-sensitive tests should launch at least one AMDGPU kernel through the dynamic path, because that validates packet layouts and executable symbol metadata in practice.
