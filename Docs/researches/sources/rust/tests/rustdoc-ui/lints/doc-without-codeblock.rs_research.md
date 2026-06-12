# Research: sources/rust/tests/rustdoc-ui/lints/doc-without-codeblock.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on doc without codeblock. The file contains 3 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Foo`, `mod foo`, `fn bar`, `impl std`, `type Output`, `fn neg`.
Attributes shape the test surface: `#![feature(rustdoc_missing_doc_code_examples)`, `#![deny(rustdoc::missing_doc_code_examples)`.
Representative first code token: `pub struct Foo;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Foo`, `mod foo`, `fn bar`, `impl std`, `type Output`, `fn neg`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustdoc_missing_doc_code_examples)`, `#![deny(rustdoc::missing_doc_code_examples)`. The file has 22 lines, giving a compact UI-test surface for golden-output review.
