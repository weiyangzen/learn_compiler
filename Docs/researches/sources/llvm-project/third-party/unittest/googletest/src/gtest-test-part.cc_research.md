# Research: sources/llvm-project/third-party/unittest/googletest/src/gtest-test-part.cc

## Purpose

`gtest-test-part.cc` implements test-part result utilities: formatting individual assertion results, storing arrays of results, extracting concise summaries, and temporarily detecting whether a new fatal failure occurred.

## Important APIs/data structures

- `TestPartResult::ExtractSummary(const char*)` removes the stack-trace suffix from a failure message.
- `operator<<(std::ostream&, const TestPartResult&)` prints file location, result type, and message.
- `TestPartResultArray::Append`, `GetTestPartResult`, and `size` manage a vector-backed result collection.
- `internal::HasNewFatalFailureHelper` installs itself as the current-thread result reporter, records whether any reported result is fatal, and forwards reports to the original reporter.

The important data structures are `TestPartResult`, `TestPartResultArray`, and the temporary reporter helper.

## Control flow

Summary extraction searches for `internal::kStackTraceMarker`; if absent, it returns the whole message, otherwise only the prefix before the marker. The stream operator selects a textual label based on `TestPartResult::type()`. Array access validates bounds and aborts through `internal::posix::Abort()` on invalid indices.

`HasNewFatalFailureHelper` captures the current per-thread reporter in its constructor, replaces it with itself, and restores the original reporter in its destructor. Its `ReportTestPartResult()` method checks `fatally_failed()`, updates an internal flag, then forwards the result to the original reporter.

## Dependencies

The file depends on `gtest/gtest-test-part.h`, `gtest/internal/gtest-port.h`, and `src/gtest-internal-inl.h` for file-location formatting, abort behavior, stack-trace marker access, and `UnitTestImpl` reporter manipulation.

## Integration points

Assertion macros and internal SPI utilities consume `TestPartResult` and `TestPartResultArray`. The fatal-failure helper supports APIs such as checking whether a block introduced a new fatal assertion while preserving normal reporting behavior. Output formatting integrates with compiler-style locations from `gtest-port.cc`.

## Risks

The temporary reporter must always restore the original reporter, so destructor execution is important. Invalid array access intentionally aborts rather than throwing or returning a sentinel. Summary extraction depends on the stack-trace marker remaining consistent with the code that appends stack traces.

## Test/build signals

Useful signals include tests for printed result formatting, success/skip/fatal/non-fatal labels, stack-trace summary extraction, invalid index death behavior, and helper detection of new fatal failures while preserving forwarded reports.
