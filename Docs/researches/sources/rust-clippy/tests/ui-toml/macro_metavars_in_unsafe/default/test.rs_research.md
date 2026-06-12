# Research: sources/rust-clippy/tests/ui-toml/macro_metavars_in_unsafe/default/test.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `macro_metavars_in_unsafe`, `no_effect`, and `not_unsafe_ptr_arg_deref`.

## Important APIs/Data Structures
functions: `f`, and `main`; structs: `Ty`; macro invocations/definitions: `macro_rules!`, `dbg!`, `nested_macro_helper!`, `m!`, `allow_works!`, `simple!`, `raw_symbol!`, `multilevel_unsafe!`, `in_function!`, and `in_function_with_unsafe!`; crate/item attributes include `feature(decl_macro)`, `warn(clippy::macro_metavars_in_unsafe)`, `allow(clippy::no_effect, clippy::not_unsafe_ptr_arg_deref)`, `macro_export`, `expect(clippy::macro_metavars_in_unsafe)`, `rustfmt::skip`, `doc(hidden)`, and `expect`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; macro definitions or expansions create syntax that the lint must inspect after expansion; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
requires nightly features declared at crate level.

## Integration Points
compile-test directives are embedded, including `//~^ macro_metavars_in_unsafe`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 6275 bytes across 290 lines.
