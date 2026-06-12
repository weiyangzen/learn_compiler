# Research: sources/rust-clippy/tests/ui-toml/wildcard_imports/wildcard_imports.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `wildcard_imports`.

## Important APIs/Data Structures
functions: `print`, `my_util_fn`, and `main`; macro invocations/definitions: `external!`; crate/item attributes include `warn(clippy::wildcard_imports)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
uses `my_crate::utils::*`, `prelude::*`, and `my_crate::utils2::*`.

## Integration Points
compile-test directives are embedded, including `//@aux-build:../../ui/auxiliary/proc_macros.rs`, and `//~^ ERROR: usage of wildcard import`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 682 bytes across 41 lines.
