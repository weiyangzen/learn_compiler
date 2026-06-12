# Research: sources/rust/src/tools/tidy/src/arg_parser/tests.rs

## Purpose

This test module validates the Clap-based tidy argument parser for full argument sets, arbitrary ordering of required options, missing required options, and `--ci` value forms.

## Important APIs and Data Structures

Important tests are `test_tidy_parser_full`, `test_tidy_parser_any_order`, the missing-required-argument tests, and `test_tidy_parse_ci_flag`. They call private `TidyArgParser::command` and `build` directly.

## Control Flow

Tests construct argv vectors, parse them with Clap, then assert typed field values in `TidyArgParser`. Error tests use `try_get_matches_from` to confirm Clap rejects missing required arguments.

## Dependencies

Dependencies are the parent parser module, `PathBuf`, and Clap's match construction. Tests rely on private methods being visible to the sibling test module.

## Integration Points

It integrates with `cargo test -p tidy` and protects the build-system contract for required paths, concurrency, extra-check parsing, bless/verbose flags, and passthrough positional args.

## Risks

Risks include brittle exact fixture paths and a missing-npm test that omits more than just npm, which still validates an error but not exclusively the named condition. Parser refactors that hide `command` or `build` will break these tests.

## Test and Build Signals

Signals are passing parser unit tests and Clap rejecting incomplete command lines as expected.
