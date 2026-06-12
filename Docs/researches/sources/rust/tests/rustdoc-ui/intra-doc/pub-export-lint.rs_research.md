# Research: sources/rust/tests/rustdoc-ui/intra-doc/pub-export-lint.rs

## Purpose
This source is a intra-doc link resolution test focused on pub export lint. The file contains 1 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `intra-doc`, `rustdoc`, `lint`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`.
Documented links or markdown references include `[aloha]`.
Representative first code token: `pub use std::task::RawWakerVTable;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
Rust dependencies/imports visible in the source include `pub use std::task::RawWakerVTable;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`. The file has 5 lines, giving a compact UI-test surface for golden-output review.
