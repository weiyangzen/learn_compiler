# Research: sources/rust/tests/rustdoc-ui/lints/custom_code_classes_in_docs-warning3.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on custom code classes in docs warning3. The file contains 6 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `trait PointeeSized`, `trait MetaSized`, `trait Sized`, `fn foo`.
Attributes shape the test surface: `#![deny(warnings)`, `#![feature(no_core, lang_items)`, `#![no_core`, `#[lang = "pointee_sized"`, `#[lang = "meta_sized"`, `#[lang = "sized"`.
Representative first code token: `#[lang = "pointee_sized"]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Rustdoc scans documentation comments and extracts 4 fenced code block marker(s) for doctest or link processing. The declared items (`trait PointeeSized`, `trait MetaSized`, `trait Sized`, `fn foo`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(warnings)`, `#![feature(no_core, lang_items)`, `#![no_core`, `#[lang = "pointee_sized"`, `#[lang = "meta_sized"`, `#[lang = "sized"`. Documentation contains 4 fenced block marker(s), which can affect doctest extraction or markdown parsing. The file has 25 lines, giving a compact UI-test surface for golden-output review.
