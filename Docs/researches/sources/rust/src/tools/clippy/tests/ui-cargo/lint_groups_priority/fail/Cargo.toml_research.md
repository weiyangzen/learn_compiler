# Research: sources/rust/src/tools/clippy/tests/ui-cargo/lint_groups_priority/fail/Cargo.toml

## Purpose
This manifest defines a focused cargo fixture used by Clippy UI-cargo tests. Its package metadata, edition, dependencies, features, or publish/rust-version settings are intentionally shaped to trigger or avoid the lint scenario named by its directory. The file has 24 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Important data is declarative TOML: tables `[package]`, `[lints.rust]`, `[lints.clippy]`, `[workspace.lints.rust]`, `[workspace.lints.clippy]`; keys `name`, `version`, `publish`, `rust_2018_idioms`, `bare_trait_objects`, `unused`, `unused_braces`, `unused_attributes`, `pedantic`, `similar_names`, `rust_2018_idioms`, `bare_trait_objects`, `pedantic`, `similar_names`. These values are the API surface consumed by cargo, Clippy configuration loading, lintcheck, rustfmt, or rustup.

## Control Flow
There is no runtime control flow in this file. Control passes to the consuming tool, which parses these keys and changes build, lint, fixture, or configuration behavior accordingly.

## Dependencies
The manifest tables include `[package]`, `[lints.rust]`, `[lints.clippy]`, `[workspace.lints.rust]`, `[workspace.lints.clippy]`; dependency declarations and package metadata are consumed by cargo or the Clippy cargo test harness.

## Integration Points
Integrated by the cargo UI test harness, which builds the surrounding fixture crate and checks lint diagnostics or reference output.

## Risks
metadata values are often intentionally minimal or invalid; normalizing them can remove the test condition; package policy fields interact with Clippy cargo lints and MSRV handling.

## Test/Build Signals
Signals come from the Clippy UI-cargo suite: the fixture is built with cargo, then diagnostics and generated reference files determine pass/fail.
