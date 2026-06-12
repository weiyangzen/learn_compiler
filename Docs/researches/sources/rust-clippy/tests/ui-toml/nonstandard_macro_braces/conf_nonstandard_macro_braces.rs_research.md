# Research: sources/rust-clippy/tests/ui-toml/nonstandard_macro_braces/conf_nonstandard_macro_braces.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `nonstandard_macro_braces`, `println_empty_string`, and `no_effect`.

## Important APIs/Data Structures
functions: `main`, `issue9913`, and `issue15594`; structs: `S`; macro invocations/definitions: `foo_bar!`, `macro_rules!`, `vec!`, `format_args!`, `println!`, `format!`, `matches!`, `quote!`, `test!`, and `test2!`; crate/item attributes include `warn(clippy::nonstandard_macro_braces)`, `allow(clippy::println_empty_string)`, `derive(proc_macro_derive::DeriveSomething)`, `rustfmt::skip`, and `expect(clippy::no_effect)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; macro definitions or expansions create syntax that the lint must inspect after expansion; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `quote::quote`; extern crates `proc_macro_derive`, and `quote`.

## Integration Points
compile-test directives are embedded, including `//@aux-build:proc_macro_derive.rs`, `//~^ nonstandard_macro_braces`, and `//~^^ nonstandard_macro_braces`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 2012 bytes across 91 lines.
