# Research: sources/rust-clippy/tests/ui-toml/disallowed_macros/disallowed_macros.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; its path and item names target the `disallowed_macros` scenario.

## Important APIs/Data Structures
functions: `main`; structs: `Derive`, `S`, and `Foo`; traits: `Y`; macro invocations/definitions: `println!`, `cfg!`, `vec!`, `expr!`, `stmt!`, `pat!`, `ty!`, `item!`, `binop!`, and `eprintln!`; crate/item attributes include `allow(unused)`, `derive(Serialize)`, and `derive(Derive)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `proc_macros::Derive`, and `serde::Serialize`; extern crates `macros`, and `proc_macros`.

## Integration Points
compile-test directives are embedded, including `//@aux-build:macros.rs`, `//@aux-build:proc_macros.rs`, and `//~^ disallowed_macros`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 1086 bytes across 64 lines.
