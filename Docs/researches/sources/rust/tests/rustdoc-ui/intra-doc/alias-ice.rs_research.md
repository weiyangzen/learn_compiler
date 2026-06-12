# Research: sources/rust/tests/rustdoc-ui/intra-doc/alias-ice.rs

## Purpose
This source is a intra-doc link resolution test focused on alias ice. The file contains 1 documentation-comment lines, so rustdoc parsing of comments is central to the case. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `type TypeAlias`, `fn some_public_item`.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`.
Documented links or markdown references include `[broken cross-reference](TypeAlias::hoge)`.
Representative first code token: `pub type TypeAlias = usize;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`type TypeAlias`, `fn some_public_item`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=1. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`. The file has 6 lines, giving a compact UI-test surface for golden-output review.
