# Research: sources/llvm-project/offload/unittests/OffloadAPI/memory/olMemcpy.cpp

## Purpose
Validates synchronous and queued memory copies across host, device, device-to-device, and global-symbol transfer paths.

## Important APIs/Data Structures
- Primary OffloadAPI calls in this file: `olCreateQueue`, `olGetSymbol`, `olGetSymbolInfo`, `olLaunchKernel`, `olMemAlloc`, `olMemFree`, `olMemcpy`, `olSyncQueue`.
- Gtest suites parsed from direct macros: `olMemcpyGlobalTest`, `olMemcpyTest`.
- Representative test cases include `SuccessHtoD`, `SuccessDtoH`, `SuccessDtoD`, `SuccessHtoHSync`, `SuccessDtoHSync`, `SuccessSizeZero`, `SuccessRoundTrip`, `SuccessWrite`, `SuccessRead`.
- Fixture dependencies in the file include `OffloadGlobalTest`, `OffloadQueueTest`.

## Control Flow
- Each gtest fixture setup acquires the required device, platform, queue, program, kernel, memory, or event handles.
- Success cases invoke the target API with valid handles and then assert returned values, state transitions, or memory contents.
- Negative cases pass null handles, invalid enum values, undersized buffers, or invalid pointers and assert OffloadAPI error results.

## Dependencies
- Includes `../common/Fixtures.hpp`, `OffloadAPI.h`, `gtest/gtest.h`.
- Depends on `Fixtures.hpp` for assertion macros and test fixtures, `Environment.hpp` for device/binary setup, and gtest for test registration.
- Also depends on device-code binaries built from `OffloadAPI/device_code` and symbol names matching host lookup strings.

## Integration Points
- Registered into an OffloadAPI unittest suite by the parent `CMakeLists.txt` when listed there.
- Runs once per discovered accelerator device for parameterized device fixtures, with host-only cases using the shared host device handle.

## Risks
- Tests are sensitive to backend support differences, so unsupported results may skip some coverage while hard failures indicate contract violations.
- Invalid-argument tests must track exact API error-code contracts as the OffloadAPI evolves.
- Memory and kernel tests depend on correct queue synchronization; missing waits can produce flaky results.

## Test/Build Signals
- Build signal: the file compiles into its suite target with OffloadAPI, gtest, and common fixtures available.
- Runtime signal: gtest reports all success and expected-error cases passing or explicitly skipped for unsupported backend functionality.
