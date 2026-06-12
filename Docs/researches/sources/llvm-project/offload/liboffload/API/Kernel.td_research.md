# Research: sources/llvm-project/offload/liboffload/API/Kernel.td

## Purpose
This TableGen file defines liboffload kernel launch sizing, optional launch properties, launch execution, occupancy query, and cooperative group-count query APIs.

## Important APIs and Data Structures
It defines `ol_kernel_launch_size_args_t`, `OL_KERNEL_LAUNCH_PROP_END`, typed enum `ol_kernel_launch_prop_type_t`, `ol_kernel_launch_prop_t`, `olLaunchKernel`, `olCalculateOptimalOccupancy`, and `olGetKernelMaxCooperativeGroupCount`.

## Control Flow
Kernel launch takes an optional queue, required device and kernel symbol, optional raw argument block, launch size struct, and optional null-terminated property array. Occupancy and cooperative group count functions query backend-specific launch limits for a kernel and launch configuration.

## Dependencies
It depends on device, queue, and symbol handles, `ol_dimensions_t`, and common TableGen validation logic.

## Integration Points
Programs expose kernel symbols that this API launches. Queue presence controls asynchronous versus synchronous execution, and device capabilities from `Device.td` affect cooperative launch support.

## Risks
The typed enumerator name `is_cooperative ` contains a trailing space in the source, which could create generated naming issues. Argument data rules require `ArgumentsSize` and `ArgumentsData` consistency. Backend support for occupancy/cooperative queries is optional.

## Test and Build Signals
Kernel launch tests, null argument tests, queue/device mismatch tests, symbol-kind tests, occupancy tests, and cooperative launch capability tests validate this API.
