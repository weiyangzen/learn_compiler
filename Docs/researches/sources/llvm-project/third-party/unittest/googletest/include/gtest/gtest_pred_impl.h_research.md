# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/gtest_pred_impl.h

## Purpose

This header implements Google Test's predicate assertion macro family for arities one through five. It is a private implementation header included through `gtest/gtest.h`, and it supplies both formatting-aware predicates (`EXPECT_PRED_FORMATn` / `ASSERT_PRED_FORMATn`) and plain boolean predicates (`EXPECT_PREDn` / `ASSERT_PREDn`).

## Important APIs/Data Structures

- `GTEST_ASSERT_(expression, on_failure)` is the core assertion reducer. It evaluates an expression as a `testing::AssertionResult`, does nothing on success, and invokes the selected failure handler with the failure message on failure.
- `AssertPred1Helper` through `AssertPred5Helper` are templated helpers that call the user predicate and build diagnostic text using expression strings and `PrintToString` values.
- `GTEST_PRED_FORMATn_` macros call user-supplied predicate-format functions with expression text plus values.
- `GTEST_PREDn_` macros call the helper templates for boolean predicates.
- Public macro surfaces are `EXPECT_PRED_FORMAT1..5`, `EXPECT_PRED1..5`, `ASSERT_PRED_FORMAT1..5`, and `ASSERT_PRED1..5`.

## Control Flow

All public macros expand into internal `GTEST_PRED_*` macros, which then expand into `GTEST_ASSERT_`. For plain predicates, the helper first evaluates `pred(v...)`. On success it returns `AssertionSuccess()`. On failure it returns `AssertionFailure()` streamed with predicate text, argument expression text, and printed argument values. `GTEST_ASSERT_` converts the result to an `AssertionResult`, selects the `else` branch only on failure, and delegates either to `GTEST_NONFATAL_FAILURE_` or `GTEST_FATAL_FAILURE_`.

## Dependencies

The header includes `gtest/gtest-assertion-result.h`, `gtest/internal/gtest-internal.h`, and `gtest/internal/gtest-port.h`. It depends on `AssertionResult`, `AssertionSuccess`, `AssertionFailure`, `PrintToString`, ambiguous-else protection, and fatal/nonfatal failure macros from the internal assertion machinery.

## Integration Points

The macros are used by the public Google Test assertion layer. Predicate-format variants integrate with assertion helpers that already produce `AssertionResult`, while plain predicate variants are an adapter from boolean-returning callables to Google Test's rich assertion result type. The source text stringification in these macros is part of the user-facing failure output contract.

## Risks

Macro arguments are intentionally evaluated inside assertion expansions, so changes must preserve single evaluation of predicate values and clear `else` binding. Adding higher arities would require repeating the helper/macro pattern and keeping diagnostics consistent. Predicate values must be printable for the plain predicate path; otherwise compilation can fail in diagnostics. Since this is macro-heavy code, small syntax changes can break statement semantics or streamed failure messages.

## Test/Build Signals

The header is compile-time exercised by tests that use `EXPECT_PRED*` and `ASSERT_PRED*`. Relevant signals are successful compilation of predicate assertions for function pointers, functors, and mixed argument types, plus runtime checks that failure messages contain predicate names, argument expressions, and printed values. Build failures are likely to appear as template or macro expansion errors in user test translation units.
