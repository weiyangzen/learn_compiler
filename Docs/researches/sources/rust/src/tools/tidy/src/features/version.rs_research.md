# Research: sources/rust/src/tools/tidy/src/features/version.rs

## Purpose

`features/version.rs` defines the version representation used by tidy feature checks. It supports explicit semantic-like Rust release versions and the special `CURRENT_RUSTC_VERSION` placeholder used during nightly stabilization work.

## Important APIs and Data Structures

`VERSION_PLACEHOLDER` is the literal accepted placeholder. `Version` has `Explicit { parts: [u32; 3] }` and `CurrentPlaceholder` variants and derives ordering traits so versions can be compared. `ParseVersionError` distinguishes integer parsing failures from the wrong number of version components. `Display` renders explicit versions as `major.minor.patch` and the placeholder as `CURRENT`.

## Control Flow

`FromStr` first checks for the placeholder. Otherwise it splits the input on `.`, parses exactly three `u32` parts, rejects too few or too many components, and returns `Version::Explicit`. `Display` formats either the numeric parts or the placeholder label.

## Dependencies

The module uses only `std::fmt`, `std::str::FromStr`, and `std::num::ParseIntError`. It has a test module gated behind `#[cfg(test)]`.

## Integration Points

`features.rs` uses this parser for `since` values in language feature tables, library stability attributes, and `src/version`. It also uses ordering to reject stabilizations newer than the current compiler version.

## Risks

The ordering derives place `CurrentPlaceholder` after explicit variants by enum discriminant order, which is intentional only if callers account for it. The `Display` text for the placeholder is not the parseable placeholder literal, so round-tripping `CurrentPlaceholder.to_string()` through `parse` would fail.

## Test and Build Signals

Unit tests in `features/version/tests.rs` cover invalid forms, valid explicit versions, comparisons, and formatting. Tidy feature checks provide integration coverage when parsing real feature metadata.
