# Research: sources/rust-clippy/tests/ui-toml/missing_docs_in_private_items/missing_docs_in_private_items.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `missing_docs_in_private_items`.

## Important APIs/Data Structures
functions: `main`, `fn_pub`, `f1`, `f2`, `f3`, `f4`, `fn_crate`, `fn_crate_doc`, `fn_crate_hidden`, and `fn_crate_expect`; structs: `StructPub`, `StructFieldPub`, `StructTuplePub`, `StructCrate`, `StructFieldCrate`, `StructTupleCrate`, `StructCrateDoc`, `StructFieldCrateDoc`, `StructTupleCrateDoc`, and `StructCrateHidden`; enums: `EnumPub`, `EnumCrate`, `EnumCrateDoc`, `EnumCrateHidden`, `EnumCrateExpect`, `E1`, `E2`, `E3`, `E4`, and `EnumPm`; traits: `TraitAliasPub`, `TraitPub`, `TraitAliasCrate`, `TraitCrate`, `TraitAliasCrateDoc`, `TraitCrateDoc`, `TraitAliasCrateHidden`, `TraitCrateHidden`, `TraitAliasCrateExpect`, and `TraitCrateExpect`; macro invocations/definitions: `macro_rules!`, `with_span!`, and `external!`; crate/item attributes include `feature(decl_macro, trait_alias)`, `deny(clippy::missing_docs_in_private_items)`, `allow(non_local_definitions)`, `macro_export`, `doc(hidden)`, `expect(clippy::missing_docs_in_private_items)`, `doc = "docs"`, and `automatically_derived`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; macro definitions or expansions create syntax that the lint must inspect after expansion; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `proc_macros::{external, with_span}`, and `m1::f2`; extern crates `proc_macros`; requires nightly features declared at crate level.

## Integration Points
compile-test directives are embedded, including `//@aux-build:../../ui/auxiliary/proc_macros.rs`, `//@revisions: default crate_root allow_unused`, `//@[default] rustc-env:CLIPPY_CONF_DIR=tests/ui-toml/missing_docs_in_private_ite`, `//@[crate_root] rustc-env:CLIPPY_CONF_DIR=tests/ui-toml/missing_docs_in_private_`, and `//@[allow_unused] rustc-env:CLIPPY_CONF_DIR=tests/ui-toml/missing_docs_in_privat`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 25344 bytes across 1167 lines.
