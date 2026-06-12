# Research: sources/llvm-project/openmp/tools/omptest/include/OmptTesterGlobals.h

## Purpose
This header declares C-linkage global functions exported by the omptest tool/library, especially OMPT entry points and device tracing controls.

## Important APIs/data structures
Declarations include `ompt_start_tool`, `start_trace`, `flush_trace`, `flush_traced_devices`, `stop_trace`, `stop_trace_devices`, and `libomptest_global_eventreporter_set_active`.

## Control flow
The header itself has no implementation. Its declarations allow C++ tests and C callback code to call into global tracing and OMPT startup functions with C linkage.

## Dependencies
It includes `<omp-tools.h>` for `ompt_start_tool_result_t` and `ompt_device_t`. It uses `extern "C"` guards for C++ compatibility.

## Integration points
Test fixtures call `flush_traced_devices` during teardown, assertion macros call it at sync points, and OpenMP runtime discovery uses `ompt_start_tool`.

## Risks
These declarations must stay in sync with the implementation and exported symbols. Since they are global C symbols, naming collisions with other OMPT tools are possible if linked incorrectly.

## Test/build signals
Link success confirms the implementation provides these symbols. Runtime signals include OMPT tool activation and successful device trace flushing/stopping.
