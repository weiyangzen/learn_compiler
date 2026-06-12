# Research: sources/rust/tests/rustdoc-ui/intra-doc/assoc-mod-inner-outer.rs

## Purpose
This source is a intra-doc link resolution test focused on assoc mod inner outer. It also exercises cross-crate or auxiliary-crate plumbing through compiletest aux builds. The file contains 2 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Struct`, `mod outer1`, `mod inner`, `mod outer2`.
Attributes shape the test surface: `#[derive(Clone)`.
Documented links or markdown references include `[crate::Struct::clone]`.
Representative first code token: `extern crate assoc_mod_inner_outer_dep;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Struct`, `mod outer1`, `mod inner`, `mod outer2`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `aux-build: assoc-mod-inner-outer-dep.rs`. Rust dependencies/imports visible in the source include `extern crate assoc_mod_inner_outer_dep;`, `pub use assoc_mod_inner_outer_dep::*;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`, `aux-build: assoc-mod-inner-outer-dep.rs`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#[derive(Clone)`. The file has 19 lines, giving a compact UI-test surface for golden-output review.
