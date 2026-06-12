# Research: sources/llvm-project/third-party/unittest/googlemock/include/gmock/gmock.h

## Purpose
This is the main public GoogleMock header. It aggregates the user-facing action, cardinality, matcher, mock method, strictness, and internal support headers, declares the public GoogleMock flags, and declares `InitGoogleMock` overloads.

## Important APIs/Data Structures
The header declares flags with `GMOCK_DECLARE_bool_(catch_leaked_mocks)`, `GMOCK_DECLARE_string_(verbose)`, and `GMOCK_DECLARE_int32_(default_mock_behavior)`. These are defined in `src/gmock.cc`.

It declares `testing::InitGoogleMock(int*, char**)`, `testing::InitGoogleMock(int*, wchar_t**)`, and `testing::InitGoogleMock()` for normal command-line, Windows Unicode, and embedded/Arduino-style environments.

## Control Flow
The header itself does not execute logic. Its include sequence forms the public API surface: actions, cardinalities, function mocker macros, matchers, extra actions/matchers, strictness wrappers, internal utilities, and port macros. Consumers call an `InitGoogleMock` overload before running tests; the implementation initializes GoogleTest and parses/removes GoogleMock flags.

## Dependencies
It directly includes `gmock-actions.h`, `gmock-cardinalities.h`, `gmock-function-mocker.h`, `gmock-matchers.h`, `gmock-more-actions.h`, `gmock-more-matchers.h`, `gmock-nice-strict.h`, `internal/gmock-internal-utils.h`, and `internal/gmock-port.h`.

## Integration Points
Most client code should include this header rather than private component headers. The source file `gmock-all.cc` intentionally includes this header first to ensure it can compile standalone in fused builds. `gmock_main.cc` uses it to initialize GoogleMock before `RUN_ALL_TESTS()`.

## Risks
Because this header is the umbrella include, changes to its include order or declarations can affect many downstream test targets. Removing an include may break clients relying on transitive APIs. Flag declarations must stay synchronized with definitions in `gmock.cc` and with parser logic.

## Test/Build Signals
The main signal is that a translation unit including only `gmock/gmock.h` can define mocks, expectations, matchers, and initialization code. Build coverage should include normal CLI, wchar_t initialization, and no-argument embedded initialization.
