# Research: sources/rust/tests/rustdoc-ui/intra-doc/non-path-primitives.rs

## Purpose
This source is a intra-doc link resolution test focused on non path primitives. The file contains 19 documentation-comment lines, so rustdoc parsing of comments is central to the case. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`, `#![feature(intra_doc_pointers)`.
Documented links or markdown references include `&#91;X&#93;([T]::not_here)`, `[Y](&[]::not_here)`, `&#91;X&#93;([]::not_here)`, `[Y]([T;N]::not_here)`, `[[T]`, `[&[]`, `[Z]([T; N]::map)`, `[\`[T; N]`, `[[]`, `[Z][]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=8. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`, `#![feature(intra_doc_pointers)`. The file has 34 lines, giving a compact UI-test surface for golden-output review.
