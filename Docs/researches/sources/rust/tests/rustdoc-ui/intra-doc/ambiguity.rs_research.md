# Research: sources/rust/tests/rustdoc-ui/intra-doc/ambiguity.rs

## Purpose
This source is a intra-doc link resolution test focused on ambiguity. The file contains 11 documentation-comment lines, so rustdoc parsing of comments is central to the case. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `fn ambiguous`, `struct ambiguous`, `macro_rules! multi_conflict`, `struct multi_conflict`, `fn multi_conflict`, `mod type_and_value`, `type _and_value`, `mod foo`, `enum bar`, `fn bar`, `struct Docs`, `mod r`.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`, `#![allow(non_camel_case_types)`, `#![allow(non_upper_case_globals)`, `#[macro_export`, `#[allow(non_camel_case_types)`.
Documented links or markdown references include `[\`ambiguous\`]`, `[ambiguous]`, `[\`multi_conflict\`]`, `[type_and_value]`, `[\`foo::bar\`]`, `[true]`, `[primitive@true]`.
Representative first code token: `pub fn ambiguous() {}`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn ambiguous`, `struct ambiguous`, `macro_rules! multi_conflict`, `struct multi_conflict`, `fn multi_conflict`, `mod type_and_value`, `type _and_value`, `mod foo`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=6. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`, `#![allow(non_camel_case_types)`, `#![allow(non_upper_case_globals)`, `#[macro_export`, `#[allow(non_camel_case_types)`. The file has 40 lines, giving a compact UI-test surface for golden-output review.
