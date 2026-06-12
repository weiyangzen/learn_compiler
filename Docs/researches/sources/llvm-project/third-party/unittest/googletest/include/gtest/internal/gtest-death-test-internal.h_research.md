# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/internal/gtest-death-test-internal.h

## Purpose

This private header defines internal abstractions and macros used to implement Google Test death tests. It separates the public `ASSERT_DEATH`, `EXPECT_DEATH`, `ASSERT_EXIT`, and debug-death macros from platform-specific child-process supervision logic.

## Important APIs/Data Structures

- Death test flag names: `kDeathTestStyleFlag`, `kDeathTestUseFork`, and `kInternalRunDeathTestFlag`.
- `DeathTest` is the abstract controller with `Create`, `AssumeRole`, `Wait`, `Passed`, `Abort`, and last-message storage.
- `DeathTest::ReturnSentinel` aborts a death test if the statement returns normally from the execute role.
- `DeathTest::TestRole` distinguishes `OVERSEE_TEST` from `EXECUTE_TEST`.
- `DeathTestFactory` and `DefaultDeathTestFactory` provide an overridable factory boundary.
- `ExitedUnsuccessfully` checks wait status semantics for death predicates.
- `MakeDeathTestMatcher` overloads convert legacy string/regex inputs to stderr matchers or pass through matcher objects.
- `InternalRunDeathTestFlag` stores parsed child-process execution target fields and closes `write_fd_` on destruction.
- `GTEST_DEATH_TEST_` is the core macro expansion for public death and exit assertions.

## Control Flow

`GTEST_DEATH_TEST_` creates a `DeathTest`, then branches by role. In `OVERSEE_TEST`, the parent waits, applies the user exit predicate, and asks `Passed` to validate stderr matching. In `EXECUTE_TEST`, the child creates a `ReturnSentinel`, executes the statement under exception handling when enabled, and aborts with `TEST_DID_NOT_DIE` if the statement returns. Failure paths jump to a generated label that streams `DeathTest::LastMessage()` into the assertion failure object. In non-debug death mode, `GTEST_EXECUTE_STATEMENT_` executes the statement but suppresses regex evaluation except for compile/use checks.

## Dependencies

The header includes `<stdio.h>`, `<memory>`, `<string>`, `gtest/gtest-matchers.h`, and `gtest/internal/gtest-internal.h`. It depends on `GTEST_HAS_DEATH_TEST`, exceptions configuration, `Matcher`, `ContainsRegex`, `RE`, `FormatFileLocation`, `posix::Close`, and assertion failure macros.

## Integration Points

Public death-test macros expand into `GTEST_DEATH_TEST_`. Platform-specific implementations provide concrete `DeathTest` behavior outside this header. Command-line parsing integrates through `GTEST_DECLARE_string_(internal_run_death_test)` and `ParseInternalRunDeathTestFlag`.

## Risks

Death tests depend on process, file descriptor, exception, and regex behavior that differs by platform. The macro uses `goto` labels and statement execution in child/parent roles, so changes can easily affect control-flow correctness. Exceptions escaping death-test statements must be reported to stderr before aborting the death test. File descriptor ownership in `InternalRunDeathTestFlag` must avoid leaks and double-closes.

## Test/Build Signals

Tests should cover passing death tests, predicate failures, stderr matcher failures, statements that return, statements that throw, invalid death-test style flags, and debug-death behavior under `NDEBUG`. Build signals vary with `GTEST_HAS_DEATH_TEST` and `GTEST_HAS_EXCEPTIONS`; unsupported platforms should compile with the guarded section excluded.
