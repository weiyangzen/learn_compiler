# Research: sources/rust-clippy/tests/ui-toml/large_stack_frames_for_macros/large_stack_frames.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `large_stack_frames`.

## Important APIs/Data Structures
functions: `foo`, `bar`, and `main`; structs: `ArrayDefault`, and `S`; macro invocations/definitions: `macro_rules!`, `println!`, and `mac!`; crate/item attributes include `warn(clippy::large_stack_frames)`, and `derive(Deserialize, Serialize)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; macro definitions or expansions create syntax that the lint must inspect after expansion.

## Dependencies
uses `serde::{Deserialize, Serialize}`; extern crates `serde`.

## Integration Points
compile-test directives are embedded, including `//@ignore-target: i686`, `//@normalize-stderr-test: "\b10000(08|16|32)\b" -> "100$$PTR"`, `//@normalize-stderr-test: "\b2500(060|120)\b" -> "250$$PTR"`, `//~^ large_stack_frames`, and `//~| large_stack_frames`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 857 bytes across 42 lines.
