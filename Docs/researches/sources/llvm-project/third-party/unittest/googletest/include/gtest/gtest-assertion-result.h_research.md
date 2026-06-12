# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/gtest-assertion-result.h

## Purpose

`gtest-assertion-result.h` defines `testing::AssertionResult`, the value type used by GoogleTest predicates and predicate-format helpers to report both a boolean assertion outcome and an optional explanatory message. It lets user predicates return richer diagnostics than a plain `bool`, especially for `EXPECT_TRUE`, `EXPECT_FALSE`, `ASSERT_TRUE`, `ASSERT_FALSE`, and `EXPECT_PRED_FORMAT*` style assertions.

## Important APIs and Data Structures

- `testing::AssertionResult` stores `success_` plus an optional `std::unique_ptr<std::string>` message buffer.
- `AssertionResult(const AssertionResult&)` and copy-swap assignment make assertion results copyable while preserving the message.
- The templated explicit constructor accepts contextually-bool-convertible values for regular boolean expressions, while SFINAE avoids stealing actual `AssertionResult` copies.
- `operator bool()` exposes the success bit; `operator!()` returns a negated assertion result.
- `message()` and deprecated `failure_message()` return the accumulated diagnostic text.
- `operator<<` overloads append arbitrary streamable values or basic ostream manipulators through `testing::Message`.
- Factory functions `AssertionSuccess()`, `AssertionFailure()`, and deprecated `AssertionFailure(const Message&)` create canonical success/failure results.

## Control Flow

Assertion macros or user predicates create an `AssertionResult`, optionally stream diagnostics into it, and return it to the GoogleTest assertion layer. The assertion layer converts it to `bool` to decide pass/fail and calls `message()` when the actual outcome does not match the macro expectation. Streaming routes through temporary `Message` objects, whose string contents are appended lazily after allocating the message string only when needed.

Negation is important for false assertions: `EXPECT_FALSE(predicate())` calls `operator!()` so a predicate can provide a success-side explanation that becomes useful when a false expectation fails.

## Dependencies

This header depends on `<memory>`, `<ostream>`, `<string>`, `<type_traits>`, `gtest/gtest-message.h`, and `gtest/internal/gtest-port.h`. It relies on `testing::Message` for stream capture and `GTEST_API_`/warning macros from the port layer for exported ABI and compiler-specific warning control.

## Integration Points

`gtest.h` includes this header and builds most comparison, string, floating-point, and predicate helpers around `AssertionResult`. Custom assertion predicates in LLVM and GoogleTest-based tests can return this type directly. The implementation body for copy construction, negation, swap, and factories is provided by the GoogleTest source library, so this public header is part of the compile-time and link-time API surface.

## Risks

The templated constructor is deliberately constrained; loosening it can create overload ambiguities or accidentally prefer bool conversion over copying an `AssertionResult`. Message storage is pointer-based to reduce assertion stack footprint, so copy, move-like assignment, and swap behavior must preserve ownership correctly. Changing `operator!()` semantics can degrade diagnostics for negative assertions. Deprecated `failure_message()` and `AssertionFailure(Message)` remain compatibility hooks.

## Test and Build Signals

Build signals include successful compilation of predicates returning `AssertionResult`, plain boolean expressions in `EXPECT_TRUE/FALSE`, and streamed diagnostics involving manipulators. Runtime signals include failure output showing custom messages, no crashes when no message was streamed, correct messages for `EXPECT_FALSE` on a successful predicate, and no ABI/export warnings on Windows builds.
