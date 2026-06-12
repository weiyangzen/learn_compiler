# Research: sources/rust-clippy/tests/ui-toml/pub_underscore_fields/pub_underscore_fields.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `pub_underscore_fields`.

## Important APIs/Data Structures
functions: `main`; structs: `PubSuper`, `PubModVisibility`, `PrivateStructPubField`, `StructWithOneViolation`, `StructWithMultipleViolations`, `AnonymousFields`, `Empty1`, `Empty2`, `Empty3`, and `PubCrate`; crate/item attributes include `allow(unused)`, `warn(clippy::pub_underscore_fields)`, `doc(hidden)`, `allow`, and `allow(clippy::pub_underscore_fields)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior.

## Dependencies
uses `std::marker::PhantomData`, and `std::marker`.

## Integration Points
compile-test directives are embedded, including `//@revisions: exported all_pub_fields`, `//@[all_pub_fields] rustc-env:CLIPPY_CONF_DIR=tests/ui-toml/pub_underscore_field`, `//@[exported] rustc-env:CLIPPY_CONF_DIR=tests/ui-toml/pub_underscore_fields/expo`, `//~^ pub_underscore_fields`, and `//~[all_pub_fields]^ pub_underscore_fields`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 2043 bytes across 79 lines.
