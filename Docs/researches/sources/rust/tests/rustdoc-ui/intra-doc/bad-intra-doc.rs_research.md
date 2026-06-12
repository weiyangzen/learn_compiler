# Research: sources/rust/tests/rustdoc-ui/intra-doc/bad-intra-doc.rs

## Purpose
This source is a intra-doc link resolution test focused on bad intra doc. The file contains 9 documentation-comment lines, so rustdoc parsing of comments is central to the case. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `intra-doc`, `rustdoc`, `no_std`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Foo`.
Attributes shape the test surface: `#![no_std`, `#![deny(rustdoc::broken_intra_doc_links)`.
Documented links or markdown references include `[\`example.com\`]`, `[\`has spaces in it\`]`, `[\`Foo.bar()\`]`, `[\`Bar\`]`, `[Foo.bar()]`.
Representative first code token: `pub struct Foo;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Foo`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=3. Crate/item attributes observed include `#![no_std`, `#![deny(rustdoc::broken_intra_doc_links)`. The file has 15 lines, giving a compact UI-test surface for golden-output review.
