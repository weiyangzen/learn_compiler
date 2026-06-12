# Research: sources/rust/tests/rustdoc-ui/intra-doc/invalid-path-separator.rs

## Purpose
This source is a intra-doc link resolution test focused on invalid path separator. The file contains 5 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`.
Documented links or markdown references include `[std:path]`, `[std:::path]`, `[std::::path]`, `[std:::::path]`, `[std2::::path]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`. The file has 18 lines, giving a compact UI-test surface for golden-output review.
