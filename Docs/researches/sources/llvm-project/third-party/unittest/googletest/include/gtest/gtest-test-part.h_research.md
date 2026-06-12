# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/gtest-test-part.h

## Purpose

`gtest-test-part.h` defines the data model and reporting interface for a single GoogleTest test part: an assertion, explicit success, explicit failure, or skip. It is the public representation consumed by result arrays, event listeners, and SPI failure interception.

## Important APIs and Data Structures

- `testing::TestPartResult` stores one part's `Type`, file name, line number, summary, and full message.
- `TestPartResult::Type` includes `kSuccess`, `kNonFatalFailure`, `kFatalFailure`, and `kSkip`.
- Accessors expose `type()`, `file_name()`, `line_number()`, `summary()`, `message()`, and predicate helpers such as `passed()`, `failed()`, `fatally_failed()`, `nonfatally_failed()`, and `skipped()`.
- `operator<<` prints a `TestPartResult`.
- `testing::TestPartResultArray` owns an ordered vector of results and exposes `Append`, `GetTestPartResult`, and `size`.
- `testing::TestPartResultReporterInterface` is the virtual sink for reported test parts.
- `testing::internal::HasNewFatalFailureHelper` temporarily installs a reporter and records whether a new fatal failure occurred.

## Control Flow

Assertion helpers create `TestPartResult` objects and report them through the current `TestPartResultReporterInterface`. The result object normalizes unknown file names to an empty stored string while exposing `nullptr` through `file_name()`, and precomputes a summary by stripping stack-trace text from the message. Arrays collect results in order for later inspection by test results or SPI helpers.

`HasNewFatalFailureHelper` installs itself as the current reporter, delegates each result to the original reporter, and tracks whether any observed part was fatal. Its destructor restores the previous reporter, allowing `ASSERT_NO_FATAL_FAILURE` and `EXPECT_NO_FATAL_FAILURE` to detect only failures produced within a statement.

## Dependencies

The header depends on `<iosfwd>`, `<ostream>`, `<string>`, `<vector>`, `gtest/internal/gtest-internal.h`, and `gtest/internal/gtest-string.h`. It relies on GoogleTest internals for reporter installation, string utilities, and exported API macros.

## Integration Points

`gtest.h` includes this header and exposes test results, event listeners, and no-fatal-failure assertions in terms of `TestPartResult`. `gtest-spi.h` uses `TestPartResultArray` and `TestPartResultReporterInterface` to intercept failures. Event listeners receive these results through the broader `TestResult` and `UnitTest` reporting pipeline.

## Risks

`TestPartResult` is copyable but not designed as a base class; adding virtual assumptions would be incorrect. Summary extraction must stay consistent with failure output and stack-trace formatting. Reporter replacement must be restored reliably to avoid cross-test contamination. File name nullability and line number `-1` are part of the public contract for unknown locations.

## Test and Build Signals

Build signals include successful use by assertions, event listeners, no-fatal-failure helpers, and SPI reporters. Runtime signals include correct classification of success, skip, fatal, and nonfatal parts; accurate summary versus full message; ordered result-array collection; proper reporter delegation; and correct detection of newly introduced fatal failures.
