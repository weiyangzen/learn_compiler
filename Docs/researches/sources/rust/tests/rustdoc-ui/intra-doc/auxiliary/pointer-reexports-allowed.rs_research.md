# Research: sources/rust/tests/rustdoc-ui/intra-doc/auxiliary/pointer-reexports-allowed.rs

## Purpose
This source is a intra-doc link resolution test focused on pointer reexports allowed. The file contains 1 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`.
Attributes shape the test surface: `#![feature(intra_doc_pointers)`, `#![crate_name = "inner"`.
Documented links or markdown references include `[some pointer](*const::to_raw_parts)`.
Representative first code token: `pub fn foo() {}`.

## Control Flow
Compiletest builds this file as an auxiliary crate before a dependent UI test uses it. The declared items (`fn foo`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling. As an auxiliary crate, its direct consumers are sibling tests that compile it before running their main rustdoc case.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(intra_doc_pointers)`, `#![crate_name = "inner"`. The file has 4 lines, giving a compact UI-test surface for golden-output review.
