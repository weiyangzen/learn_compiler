# Research: sources/rust/tests/rustdoc-ui/intra-doc/broken-reexport.rs

## Purpose
This source is a intra-doc link resolution test focused on broken reexport. It also exercises cross-crate or auxiliary-crate plumbing through compiletest aux builds. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`.
Representative first code token: `extern crate intra_doc_broken;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `aux-build:intra-doc-broken.rs`. Rust dependencies/imports visible in the source include `extern crate intra_doc_broken;`, `pub use intra_doc_broken::foo;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
Compiletest/rustdoc directives include `aux-build:intra-doc-broken.rs`, `check-pass`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`. The file has 8 lines, giving a compact UI-test surface for golden-output review.
