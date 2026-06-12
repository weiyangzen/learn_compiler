# Research: sources/rust/compiler/rustc_lint/src/nonstandard_style/tests.rs

## Purpose

This file provides unit coverage for the camel-case helper logic in `nonstandard_style.rs`. It validates both detection via `is_upper_camel_case` and rewriting via `to_upper_camel_case`.

## Important APIs and Data Structures

The test imports `is_upper_camel_case` and `to_upper_camel_case` from the parent module. It contains one test function, `camel_case`, with assertions over ASCII, numeric, underscore, titlecase, and Greek sigma cases.

## Control Flow

The test executes a sequence of direct assertions. It checks that `userData` becomes `UserData`, `X86_64` is accepted, doubled underscores collapse, underscores around numeric boundaries are removed when appropriate, all-caps underscore names convert to title-style words, and final sigma behavior remains stable. A Georgian case is commented out with a FIXME because of suspected Unicode titlecase data issues.

## Dependencies

Dependencies are limited to the parent module helpers and Rust's built-in test harness. The helper behavior itself depends on Unicode case conversion in the standard library.

## Integration Points

The parent file includes this test module behind `#[cfg(test)]`. It is a direct regression suite for suggestion-generation behavior used by the `non_camel_case_types` lint.

## Risks

The tests cover important conversion examples but not every path in the naming lint. Unicode data changes can affect expected behavior. The commented Georgian case records a known gap rather than asserting unstable behavior.

## Test/Build Signals

`cargo test` or the compiler crate's unit-test target should run `camel_case`. Failures indicate helper behavior drift that would affect lint suggestions, even if the lint detection code still compiles.
