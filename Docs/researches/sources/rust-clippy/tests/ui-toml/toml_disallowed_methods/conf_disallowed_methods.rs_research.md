# Research: sources/rust-clippy/tests/ui-toml/toml_disallowed_methods/conf_disallowed_methods.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `needless_raw_strings`, `disallowed_methods`, and `useless_vec`.

## Important APIs/Data Structures
functions: `local_fn`, `method`, `provided_method`, `implemented_method`, `f`, `main`, `test`, and `explicit`; structs: `Struct`; traits: `Trait`; macro invocations/definitions: `vec!`; crate/item attributes include `allow(clippy::needless_raw_strings)`, `warn(clippy::disallowed_methods)`, and `allow(clippy::useless_vec)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; async blocks/functions are present so the fixture covers lowered future state and await-sensitive lint logic; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `futures::stream::{empty, select_all}`, `regex::Regex`, `std::convert::identity`, `std::hint::black_box as renamed`, `std::pin::Pin`, and `std::task::Context`; extern crates `futures`, and `regex`.

## Integration Points
compile-test directives are embedded, including `//~^ disallowed_methods`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 2240 bytes across 98 lines.
