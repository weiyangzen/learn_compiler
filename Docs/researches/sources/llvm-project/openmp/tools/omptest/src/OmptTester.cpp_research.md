# Research: sources/llvm-project/openmp/tools/omptest/src/OmptTester.cpp

## Purpose
Provides the actual OMPT tool entry points for ompTest. It registers OMPT callbacks, forwards runtime events to `OmptCallbackHandler`, manages optional EMI callbacks and device tracing, and exposes C hooks for trace control and reporter activation.

## Important APIs/Data Structures
Important exports are `ompt_initialize`, `ompt_finalize`, `ompt_start_tool`, `start_trace`, `flush_trace`, `flush_traced_devices`, `stop_trace`, and `libomptest_global_eventreporter_set_active`. Static state includes `UseEMICallbacks`, `UseTracing`, `RunAsTestSuite`, tracing function pointers, `NextOpId`, and `TracedDevices`.

## Control Flow
`ompt_initialize` resolves `ompt_set_callback`, reads environment flags, registers host/device/target callbacks, creates an `OmptEventReporter`, and suppresses reporting for test-suite mode. Device initialization resolves tracing entry points and starts tracing. Buffer completion walks trace records, emits `BufferRecord` events, and frees owned buffers.

## Dependencies
Depends on `OmptTester.h`, `EnvHelper.h`, `OmptCallbackHandler`, OMPT runtime ABI, atomics, assertions, C allocation, and sleep support included through headers.

## Integration Points
Loaded by the OpenMP runtime via `ompt_start_tool`. It is the bridge between raw OMPT callbacks and ompTest asserters/reporters. Environment variables `OMPTEST_USE_OMPT_EMI`, `OMPTEST_USE_OMPT_TRACING`, and `OMPTEST_RUN_AS_TESTSUITE` configure behavior.

## Risks
Target map callbacks are registered but unimplemented and assert if invoked. EMI callbacks assert non-null `codeptr_ra` and mutate OMPT data fields for synthetic IDs. Trace function pointers are process-global and tied to device initialization order.

## Test/Build Signals
Builds as part of the `omptest` library. Standalone unit tests use exported macros and flushing hooks; full behavior requires OpenMP OMPT runtime integration.
