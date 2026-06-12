# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/gtest-spi.h

## Purpose

`gtest-spi.h` exposes GoogleTest service-provider interfaces used to test GoogleTest itself and frameworks layered on top of it. It lets tests intercept reported assertion results and assert that code produces exactly one fatal or nonfatal GoogleTest failure containing expected text.

## Important APIs and Data Structures

- `testing::ScopedFakeTestPartResultReporter` installs a temporary `TestPartResultReporterInterface`.
- `ScopedFakeTestPartResultReporter::InterceptMode` selects `INTERCEPT_ONLY_CURRENT_THREAD` or `INTERCEPT_ALL_THREADS`.
- The reporter appends intercepted `TestPartResult` objects into a caller-provided `TestPartResultArray`.
- `testing::internal::SingleFailureChecker` verifies in its destructor that captured results contain exactly one failure of the expected type and substring.
- `EXPECT_FATAL_FAILURE` and `EXPECT_FATAL_FAILURE_ON_ALL_THREADS` validate fatal GoogleTest failures.
- `EXPECT_NONFATAL_FAILURE` and `EXPECT_NONFATAL_FAILURE_ON_ALL_THREADS` validate nonfatal GoogleTest failures.

## Control Flow

Each `EXPECT_*_FAILURE` macro creates a local `TestPartResultArray`, constructs a `SingleFailureChecker`, installs a scoped fake reporter, executes the user statement, then lets the reporter and checker destruct. The reporter restores the previous result reporter in its destructor. The checker inspects captured results and emits a nonfatal failure if count, severity, or substring expectations are not met.

Fatal-failure macros wrap the statement in a generated helper class with a static `Execute()` method, which enforces the documented restriction that the statement cannot reference local non-static variables. Nonfatal-failure macros execute the statement directly inside a guarded branch, so local variables and members are allowed.

## Dependencies

This header includes `<string>` and `gtest/gtest.h`, depending on the full public GoogleTest API, especially `TestPartResult`, `TestPartResultArray`, result reporter interfaces, failure types, and `AlwaysFalse/AlwaysTrue` helpers from internals.

## Integration Points

The SPI macros are used by GoogleTest's own tests and by libraries that need to verify their GoogleTest integration emits failures correctly. They hook into the same result-reporting path used by assertion macros in `gtest.h` and the current `UnitTest` implementation. The all-threads mode integrates with the global reporter path rather than only thread-local reporting.

## Risks

These macros intentionally exercise failure reporting and have stricter syntax limitations than ordinary assertions. Fatal-failure macros cannot reference local non-static variables or return values, and none of the SPI macros support streamed messages. Refactoring the similar macro bodies into a shared helper can break preprocessing for statements containing macros with unprotected commas. Reporter restoration must be exception/early-return safe to avoid contaminating later tests.

## Test and Build Signals

Build signals include compiling all four SPI macros with statements that generate fatal and nonfatal failures, plus statements containing macro-expanded commas. Runtime signals include exactly-one-failure validation, correct substring matching, correct current-thread versus all-thread interception, reporter restoration after exceptions or returns, and no leaked captured failures into subsequent tests.
