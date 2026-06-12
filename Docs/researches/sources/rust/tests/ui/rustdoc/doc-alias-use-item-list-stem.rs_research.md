# Research: sources/rust/tests/ui/rustdoc/doc-alias-use-item-list-stem.rs
## Purpose
This listed file exercises rustdoc-specific attributes, feature gates, and documentation diagnostics for `doc-alias-use-item-list-stem`. Source comments summarize the scenario as: Check that we don't ICE on `#[doc(alias)]`es placed on use items with list stems. issue: <https://github.com/rust-lang/rust/issues/138723>. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#[doc(alias = "empty")]`, `#[doc(alias = "id")]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `{}`, `{std::convert::identity}`.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- rustdoc diagnostics can shift when attribute validation, feature gates, or rendered documentation collection changes.

## Test/Build Signals
- Compiletest directives observed: `check-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#[doc(alias = "empty")]`, `#[doc(alias = "id")]`.
- Source size: 11 line(s), 267 byte(s), from the listed file only.
