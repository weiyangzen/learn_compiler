# Research: sources/llvm-project/offload/unittests/OffloadAPI/memory/olGetMemInfoSize.cpp

## Purpose
Exercises OffloadAPI behavior around `olGetMemInfoSize` with gtest success and error-path coverage.

## Important APIs/Data Structures
- Primary OffloadAPI calls in this file: `olGetMemInfoSize`, `olMemAlloc`, `olMemFree`.
- Gtest suites parsed from direct macros: `olGetMemInfoSizeTest`.
- Representative test cases include `SuccessDevice`, `SuccessBase`, `SuccessSize`, `SuccessType`, `InvalidSymbolInfoEnumeration`, `InvalidNullPointer`.
- Uses `ASSERT_ERROR` to verify precise error codes on invalid arguments or unsupported states.

## Control Flow
- Each gtest fixture setup acquires the required device, platform, queue, program, kernel, memory, or event handles.
- Success cases invoke the target API with valid handles and then assert returned values, state transitions, or memory contents.
- Negative cases pass null handles, invalid enum values, undersized buffers, or invalid pointers and assert OffloadAPI error results.

## Dependencies
- Includes `OffloadAPI.h`, `../common/Fixtures.hpp`.
- Depends on `Fixtures.hpp` for assertion macros and test fixtures, `Environment.hpp` for device/binary setup, and gtest for test registration.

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
