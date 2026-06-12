# Research: sources/rust-clippy/tests/ui/attrs.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `inline_always`, `deprecated_semver`, `assertions_on_constants`, `missing_docs_in_private_items`, `panic`, and `unreachable`.

## Important APIs/Data Structures
functions: `test_attr_lint`, `false_positive_expr`, `false_positive_stmt`, `empty_and_false_positive_stmt`, and `main`; macro invocations/definitions: `assert!`, and `unreachable!`; crate/item attributes include `warn(clippy::inline_always, clippy::deprecated_semver)`, `allow(clippy::assertions_on_constants)`, `allow(clippy::missing_docs_in_private_items, clippy::panic, clippy::unreachable)`, `inline(always)`, `deprecated(since = "forever")`, `deprecated(since = "1")`, `deprecated(since = "0.1.1")`, and `deprecated(since = "TBD")`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compile-test directives are embedded, including `//~^ inline_always`, and `//~^ deprecated_semver`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 812 bytes across 40 lines.
