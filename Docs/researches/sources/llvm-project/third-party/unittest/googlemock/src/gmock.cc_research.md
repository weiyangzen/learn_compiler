# Research: sources/llvm-project/third-party/unittest/googlemock/src/gmock.cc

## Purpose
This file defines GoogleMock's public flags and implements `InitGoogleMock`, including command-line parsing and removal of recognized GoogleMock flags after GoogleTest initialization.

## Important APIs/Data Structures
It defines `catch_leaked_mocks`, `verbose`, and `default_mock_behavior` through `GMOCK_DEFINE_*` macros. Internal parser helpers include `ParseGoogleMockFlagValue`, overloads of `ParseGoogleMockFlag` for bool/string/int32, and templated `InitGoogleMockImpl`.

Public overloads implemented are `testing::InitGoogleMock(int*, char**)`, `testing::InitGoogleMock(int*, wchar_t**)`, and `testing::InitGoogleMock()`.

## Control Flow
`InitGoogleMockImpl` first calls `InitGoogleTest(argc, argv)` because GoogleMock depends on GoogleTest. It then scans arguments from index 1, tries each known `--gmock_` flag, updates the corresponding flag value on success, removes recognized arguments by shifting `argv` left, decrements `argc`, and continues scanning.

The no-argument overload creates a dummy `argc/argv` pair and delegates to the same implementation.

## Dependencies
It includes `gmock/gmock.h`, `<string>`, and `gmock/internal/gmock-port.h`. Parsing uses GoogleTest utilities such as `StreamableToString`, `Message`, and `ParseInt32` through included headers.

## Integration Points
`gmock/gmock.h` declares the flags and initialization overloads. `gmock_main.cc` calls `InitGoogleMock` before `RUN_ALL_TESTS()`. Runtime code in spec builders and internal utilities reads these flags for leak detection, verbosity, and default uninteresting-call behavior.

## Risks
Flag parsing treats bool values as false only when the value starts with `0`, `f`, or `F`; omitted bool and int values are accepted by the parser path where allowed, subject to type conversion. Recognized flags are removed from `argv`, so callers relying on original argument positions must account for mutation.

## Test/Build Signals
Tests should cover parsing all three flags, argument removal and `argc` updates, unknown flag preservation, wchar_t argv handling, no-argument initialization, invalid int diagnostics, and idempotent interaction with prior `InitGoogleTest` calls.
