# Research: sources/llvm-project/offload/plugins-nextgen/level_zero/include/L0Interop.h

## Purpose
This header defines the small Level Zero-specific payload used for OpenMP interop. It gives interop consumers access to an immediate command list associated with a Level Zero targetsync object.

## Important APIs/Data Structures
`llvm::omp::target::plugin::L0Interop::Property` contains one field, `ze_command_list_handle_t ImmCmdList`. The property struct is intentionally minimal and stores the Level Zero command-list handle needed by integration code.

## Control Flow
There is no executable control flow. `L0DeviceTy::createInterop`, `releaseInterop`, and interop barrier/flush methods in the plugin are expected to populate and consume this property.

## Dependencies
The file assumes `ze_command_list_handle_t` is already visible from Level Zero API headers included before or by users of this header. It has no direct include of `ze_api.h`.

## Integration Points
`L0Device.h` declares interop creation and selection methods, while `L0Plugin.h` declares queue flush and barrier methods for interop values. This header provides the shared property shape for those implementations.

## Risks
Because this header does not include `ze_api.h` directly, include ordering matters. The single-handle shape may need extension if future interop requirements expose context, device, queue, or event handles. Lifetime ownership is external; the struct does not clarify whether `ImmCmdList` is borrowed or owned.

## Test/Build Signals
Build tests should include this header in the same patterns used by Level Zero interop implementation files. Runtime interop tests should verify that targetsync exposes a valid immediate command list and that release paths do not destroy handles still in use.
