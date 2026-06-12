# Research: sources/rust-clippy/tests/ui-toml/private-doc-errors/doc_lints.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `unnecessary_safety_doc`, `missing_errors_doc`, and `missing_panics_doc`.

## Important APIs/Data Structures
functions: `you_dont_see_me`, `only_crate_wide_accessible`, `private`, `f`, `test`, and `main`; structs: `S`, and `T`; macro invocations/definitions: `Boo!`, `unimplemented!`, `safe!`, `Unnecessary!`, and `panic!`; crate/item attributes include `deny(`, `doc(hidden)`, `warn(clippy::missing_errors_doc)`, and `test`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//~^ ERROR: safe function's docs have unnecessary `# Safety` section`, `//~| ERROR: docs for function returning `Result` missing `# Errors` section`, `//~| ERROR: docs for function which may panic missing `# Panics` section`, and `//~^ ERROR: unsafe function's docs are missing a `# Safety` section`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 1359 bytes across 60 lines.
