# Research: sources/rust-clippy/tests/ui-toml/toml_disallowed_fields/conf_disallowed_fields.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `disallowed_fields`, and `match_single_binding`.

## Important APIs/Data Structures
functions: `b`, and `main`; structs: `X`; enums: `Z`; crate/item attributes include `warn(clippy::disallowed_fields)`, and `allow(clippy::match_single_binding)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `std::ops::{Range, RangeTo}`, and `crate::X as Y`.

## Integration Points
compile-test directives are embedded, including `//~^ disallowed_fields`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 869 bytes across 50 lines.
