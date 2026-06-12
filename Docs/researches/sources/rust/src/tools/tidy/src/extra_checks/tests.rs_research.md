# Research: sources/rust/src/tools/tidy/src/extra_checks/tests.rs

## Purpose

This test module validates parsing of the `--extra-checks` argument grammar for optional tidy checks.

## Important APIs and Data Structures

Important test inputs cover modifiers `auto` and `if-installed` in both orders, language-only checks such as `spellcheck`, kind-specific checks such as `js:lint`, and invalid strings mapped to `ExtraCheckParseError` variants.

## Control Flow

Each test case calls `ExtraCheckArg::from_str` and compares the result to an expected `ExtraCheckArg` or exact parse error. The tests exercise parser state transitions without running external tools.

## Dependencies

Dependencies are private types from `extra_checks::mod.rs`: `ExtraCheckArg`, `ExtraCheckKind`, `ExtraCheckLang`, and `ExtraCheckParseError`, plus standard `FromStr`.

## Integration Points

It integrates with `cargo test -p tidy` and protects the CLI grammar accepted by `extra_checks::check`.

## Risks

Risks include tight coupling to private enum names and exact error variants. Adding a new language or kind requires updating both parser support and these tests.

## Test and Build Signals

Signals are passing parser unit tests. They do not validate tool availability, virtualenv creation, or external command behavior.
