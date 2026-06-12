# Research: sources/rust-clippy/tests/ui-toml/excessive_nesting/excessive_nesting.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `excessive_nesting`, `let_and_return`, `redundant_closure_call`, `no_effect`, `unnecessary_operation`, and `never_loop`.

## Important APIs/Data Structures
functions: `a`, `b`, `c`, `lmao`, `bb`, `cc`, `l`, `a_but_not`, and `main`; structs: `A`, `B`, `C`, and `D`; traits: `Lol`; macro invocations/definitions: `macro_rules!`, `println!`, `external!`, `with_span!`, `xx!`, and `warning!`; crate/item attributes include `rustfmt::skip`, `feature(custom_inner_attributes)`, `warn(clippy::excessive_nesting)`, `allow(`, `macro_use`, and `allow(clippy::excessive_nesting)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; async blocks/functions are present so the fixture covers lowered future state and await-sensitive lint logic; macro definitions or expansions create syntax that the lint must inspect after expansion; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `a::{b::{c::{d::{e::{f::{}}}}}}`; extern crates `proc_macros`; requires nightly features declared at crate level.

## Integration Points
compile-test directives are embedded, including `//@aux-build:../../ui/auxiliary/proc_macros.rs`, `//~^ excessive_nesting`, and `//~| excessive_nesting`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 5210 bytes across 238 lines.
