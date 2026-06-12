# Research: sources/rust/src/tools/tidy/src/features/tests.rs

## Purpose

This file contains the unit coverage for the feature attribute parser in `features.rs`. It focuses on proving that `find_attr_val` can extract relevant keys from a stability attribute without requiring a full Rust parser.

## Important APIs and Data Structures

The only test, `test_find_attr_val`, imports `super::*` and exercises `find_attr_val` with the keys `feature`, `issue`, and `since`. The input is a single `#[unstable(...)]`-style string.

## Control Flow

The test builds a representative stability attribute string, calls `find_attr_val` three times, and asserts that existing keys return `Some(...)` while the absent `since` key returns `None`.

## Dependencies

It depends directly on the private helper APIs in `features.rs` through Rust's test-only child module visibility. It also indirectly depends on the regex patterns inside `find_attr_val`.

## Integration Points

The module is included by `#[cfg(test)] mod tests;` in `features.rs`, so it is compiled only for tidy crate unit tests. It guards behavior used by library feature scanning.

## Risks

Coverage is narrow: it does not exercise whitespace variants, multiline attributes, malformed attributes, or `since` extraction. Regex changes can still regress cases not represented by the single sample string.

## Test and Build Signals

Run `cargo test -p tidy features::tests::test_find_attr_val` from the Rust workspace context, or the broader tidy test target. A failure here means the attribute parser no longer recognizes core stability metadata.
