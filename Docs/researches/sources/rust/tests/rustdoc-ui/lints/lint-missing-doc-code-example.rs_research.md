# Research: sources/rust/tests/rustdoc-ui/lints/lint-missing-doc-code-example.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on lint missing doc code example. The file contains 32 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn test`, `mod module1`, `mod module2`, `mod module3`, `type Type`, `struct Struct`, `enum Enum`, `union Union`, `impl Clone`, `fn clone`, `impl Struct`, `fn bar`, plus 5 more items.
Attributes shape the test surface: `#![feature(rustdoc_missing_doc_code_examples)`, `#![deny(missing_docs)`, `#![deny(rustdoc::missing_doc_code_examples)`, `#[allow(missing_docs)`, `#[allow(rustdoc::missing_doc_code_examples)`, `#[repr(C)`, `#[derive(Clone)`, `#[doc(hidden)`.
Documented links or markdown references include `[doc(hidden)]`.
Representative first code token: `pub fn test() {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Rustdoc scans documentation comments and extracts 8 fenced code block marker(s) for doctest or link processing. The declared items (`fn test`, `mod module1`, `mod module2`, `mod module3`, `type Type`, `struct Struct`, `enum Enum`, `union Union`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustdoc_missing_doc_code_examples)`, `#![deny(missing_docs)`, `#![deny(rustdoc::missing_doc_code_examples)`, `#[allow(missing_docs)`, `#[allow(rustdoc::missing_doc_code_examples)`, `#[repr(C)`, `#[derive(Clone)`, `#[doc(hidden)`. Documentation contains 8 fenced block marker(s), which can affect doctest extraction or markdown parsing. The file has 105 lines, giving a compact UI-test surface for golden-output review.
