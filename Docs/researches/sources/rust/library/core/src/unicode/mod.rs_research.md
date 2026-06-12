# Research: sources/rust/library/core/src/unicode/mod.rs

## Purpose

This file is the internal Unicode module facade for `core`. It exposes generated Unicode property lookups, case-conversion tables, printable-character logic, and the current Unicode version to other standard-library components.

## Important APIs and Data Structures

- `pub use unicode_data::conversions` exposes case conversion helpers for allocation-aware users outside `core`.
- Crate-visible aliases expose property lookup functions such as `Alphabetic`, `Case_Ignorable`, `Grapheme_Extend`, `Lowercase`, `Lt`, `N`, `Uppercase`, and `White_Space`.
- `pub(crate) mod printable` contains generated printability checks.
- `pub mod unicode_data` contains generated tables and lookup algorithms.
- `UNICODE_VERSION` forwards `unicode_data::UNICODE_VERSION`.

## Control Flow

There is little runtime control flow in this module. It imports generated submodule functions and assigns stable internal names used by `char` and `str` implementations. Callers enter the generated lookup functions directly through these re-exported aliases.

## Dependencies

This module depends on sibling files `unicode_data.rs` and `printable.rs`. It has no external runtime dependency beyond the generated code and is marked unstable and hidden because it is not public user-facing API.

## Integration Points

The module is consumed by core character classification, case conversion, formatting, and string behavior. `UNICODE_VERSION` is a public constant documenting the Unicode data version that standard-library Unicode behavior is based on.

## Risks

The main risk is mismatched generated data and facade exports. Renaming or moving lookup aliases can break internal `char`/`str` code. Unicode version changes intentionally alter behavior and must be coordinated with generated tables, tests, and release notes where applicable.

## Test and Build Signals

Build success confirms all generated module names and aliases line up. Unicode conformance tests, `char` property tests, case conversion tests, and formatting tests are the main behavioral signals. The `UNICODE_VERSION` value should match the generated data source.
