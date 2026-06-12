# Research: sources/rust-clippy/tests/ui-toml/min_ident_chars/auxiliary/extern_types.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; its path and item names target the `auxiliary` scenario.

## Important APIs/Data Structures
structs: `Aaa`, and `Bbb`; crate/item attributes include `allow(nonstandard_style, unused)`.

## Control Flow
control flow is minimal; compile-test value comes from declarations and static analysis-visible syntax.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 144 bytes across 9 lines.
