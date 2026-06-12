# Research: sources/rust-clippy/tests/ui-toml/strict_non_send_fields_in_send_ty/test.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `non_send_fields_in_send_ty`.

## Important APIs/Data Structures
functions: `main`; structs: `NoGeneric`, `MultiField`, and `HeuristicTest`; enums: `MyOption`; crate/item attributes include `warn(clippy::non_send_fields_in_send_ty)`, and `feature(extern_types)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `std::rc::Rc`; requires nightly features declared at crate level.

## Integration Points
compile-test directives are embedded, including `//~^ non_send_fields_in_send_ty`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 949 bytes across 47 lines.
