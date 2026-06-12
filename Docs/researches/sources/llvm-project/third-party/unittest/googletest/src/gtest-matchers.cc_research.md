# Research: sources/llvm-project/third-party/unittest/googletest/src/gtest-matchers.cc

## Purpose

`gtest-matchers.cc` provides the small matcher implementation needed by GoogleTest core, especially so death-test APIs can accept matcher arguments for stderr output without depending on the full GoogleMock implementation.

## Important APIs/data structures

- `Matcher<const std::string&>::Matcher(const std::string&)`
- `Matcher<const std::string&>::Matcher(const char*)`
- `Matcher<std::string>::Matcher(const std::string&)`
- `Matcher<std::string>::Matcher(const char*)`
- When string-view support is enabled, corresponding constructors for `Matcher<const internal::StringView&>` and `Matcher<internal::StringView>`.

Each constructor converts the supplied string-like value to an equality matcher via `Eq(...)`.

## Control flow

There is no complex runtime flow. Construction assigns `*this` from `Eq(...)`, normalizing C strings and string views into `std::string` where needed. Feature gating adds string-view overloads only when `GTEST_INTERNAL_HAS_STRING_VIEW` is defined.

## Dependencies

The file depends on `gtest/gtest-matchers.h` for `Matcher` and `Eq`, `<string>`, `gtest/internal/gtest-internal.h`, and `gtest/internal/gtest-port.h` for internal type and feature macros.

## Integration points

Death tests use `Matcher<const std::string&>` to evaluate captured stderr. This file also supports standalone GoogleTest users who use string equality matchers without bringing in GoogleMock. It is included by `gtest-all.cc`.

## Risks

The main risk is ABI/API compatibility with optional string-view support and with GoogleMock's richer matcher implementation. Constructors must keep matching semantics simple and predictable: a string literal should mean equality to that literal, not regex or substring matching.

## Test/build signals

Relevant tests construct matchers from `std::string`, `const char*`, and string-view types when enabled, then verify equality-match behavior. Death-test tests that pass literal or string matchers for stderr provide integration coverage.
