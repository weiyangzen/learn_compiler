# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/gtest-death-test.h

## Purpose

`gtest-death-test.h` defines the public GoogleTest death-test API. Death tests verify that a statement terminates the process with an expected exit status and stderr output, while preserving normal fatal/nonfatal assertion behavior in the parent test process.

## Important APIs and Data Structures

- `GTEST_DECLARE_string_(death_test_style)` exposes the `fast` versus `threadsafe` death-test mode flag.
- `testing::internal::InDeathTestChild()` reports whether execution is currently in the child process context when death tests are enabled.
- `ASSERT_EXIT(statement, predicate, matcher)` and `EXPECT_EXIT(statement, predicate, matcher)` verify process termination with a caller-provided exit-status predicate and stderr matcher.
- `ASSERT_DEATH(statement, matcher)` and `EXPECT_DEATH(statement, matcher)` specialize exit checks to unsuccessful termination.
- `testing::ExitedWithCode` is a predicate object for normal exits with a specific code.
- `testing::KilledBySignal` is available on non-Windows, non-Fuchsia platforms for signal-termination checks.
- `EXPECT_DEBUG_DEATH` and `ASSERT_DEBUG_DEATH` run as death tests in debug builds but execute the statement directly under `NDEBUG`.
- `GTEST_UNSUPPORTED_DEATH_TEST`, `EXPECT_DEATH_IF_SUPPORTED`, and `ASSERT_DEATH_IF_SUPPORTED` provide compile-compatible warnings on platforms without death-test support.

## Control Flow

When death tests are supported, the public macros lower to `GTEST_DEATH_TEST_` from `gtest/internal/gtest-death-test-internal.h`. The parent process validates preconditions, launches or forks a child depending on `death_test_style`, executes the statement in the child, waits for termination, and then checks the raw exit status plus captured stderr against the predicate and matcher. `ASSERT_*` variants report fatal failures; `EXPECT_*` variants report nonfatal failures.

For unsupported platforms, `GTEST_UNSUPPORTED_DEATH_TEST` compiles the statement and regex in an unreachable branch, emits a warning, and returns a streamable `Message` object so user code with appended diagnostics still compiles.

## Dependencies

The header depends directly on `gtest/internal/gtest-death-test-internal.h`, which supplies macro plumbing, regex support, exit predicates such as `ExitedUnsuccessfully`, and platform feature macros. It also depends on the port layer for `GTEST_HAS_DEATH_TEST`, OS feature detection, logging, `AlwaysTrue/AlwaysFalse`, and warning suppression.

## Integration Points

`gtest.h` includes this header as part of the normal public API. Death-test macros interact with the core result reporter through fatal/nonfatal failure macros, with regex matchers from GoogleTest internals, and with platform-specific child-process implementations in the GoogleTest source library. LLVM tests that use `ASSERT_DEATH`, `EXPECT_DEATH`, or debug death checks depend on this file for macro semantics and platform fallback behavior.

## Risks

Death-test behavior is highly platform-sensitive: fork safety, thread count warnings, PATH handling in `threadsafe` mode, signal interpretation, and regex feature differences can all alter test outcomes. The unsupported macro must compile but not execute user statements, or cross-platform tests will either fail to build or run unsafe code. Debug death macros intentionally expose side effects only in optimized builds, so changing `NDEBUG` handling can break tests that assert side-effect differences.

## Test and Build Signals

Build signals include successful compilation on platforms with and without `GTEST_HAS_DEATH_TEST`, including streamed messages after `EXPECT_DEATH_IF_SUPPORTED`. Runtime signals include correct child-process isolation, expected fatal versus nonfatal reporting, stderr matcher behavior for both string regexes and matchers, correct exit-code and signal predicates, and stable `EXPECT_DEBUG_DEATH` behavior in debug versus release builds.
