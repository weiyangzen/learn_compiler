# Research: sources/llvm-project/offload/liboffload/API/OffloadAPI.td

## Purpose
This is the root TableGen file for the generated liboffload API.

## Important APIs and Data Structures
It does not define APIs directly; it includes `APIDefs.td` first, then includes API definition files for common, platform, device, memory, queue, event, program, kernel, and symbol areas.

## Control Flow
The include order is the meaningful control flow. Base definitions must be loaded before dependent API files, and common definitions precede files that use shared handles and result types.

## Dependencies
It depends on all included `.td` files existing and being compatible with the TableGen backend invoked by the API CMake file.

## Integration Points
`CMakeLists.txt` sets this file as `LLVM_TARGET_DEFINITIONS`, so all generated liboffload headers and include fragments are derived from this aggregation.

## Risks
The file includes `Queue.td` and `Symbol.td`, which are not part of this work item; changes there still affect generation from this root. Include ordering mistakes can break references to common types.

## Test and Build Signals
Successful `OffloadGenerate` execution is the primary signal. Generated API diffs reflect any changes to included definitions.
