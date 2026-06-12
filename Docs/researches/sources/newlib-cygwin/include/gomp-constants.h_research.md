# Research: sources/newlib-cygwin/include/gomp-constants.h

## Purpose
Defines ABI constants shared between GCC and libgomp for OpenMP/OpenACC offloading, tasking, device selection, plugin versioning, launch arguments, and target argument encoding.

## Important APIs/Data Structures
`enum gomp_map_kind` encodes mapping actions and internal special forms. Helper macros classify map kinds for copy, pointer, and always-copy behavior. Constants define async values, device IDs, task flags, target flags, plugin versions and packing, gang/worker/vector dimensions, launch-argument packing/unpacking, and target-argument device/id/value fields including HSA-specific attributes.

## Control Flow
There is no executable flow. GCC encodes clauses and runtime calls using these values; libgomp decodes them to allocate, copy, release, launch, or synchronize offload work.

## Dependencies
No headers are included. The comments identify synchronization requirements with libgomp public headers and plugin interfaces.

## Integration Points
Used by GCC code generation, libgomp runtime, OpenACC/OpenMP headers/modules, and device plugins for PTX, MIC, and HSA.

## Risks
This is a compiler/runtime ABI. Changing values without coordinated GCC/libgomp/plugin updates causes offload misbehavior. Map-kind bitfields are dense; classification macros rely on special flag layout.

## Test/Build Signals
Signals include GCC/libgomp builds, OpenMP/OpenACC offload tests for mapping modes and target flags, plugin version negotiation tests, task flag tests, and launch argument encoding/decoding tests.
