# Research: sources/rust/tests/rustdoc-ui/intra-doc/auxiliary/inner-crate-doc.rs

## Purpose
This source is a intra-doc link resolution test focused on inner crate doc. The file contains 1 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.

## Control Flow
Compiletest builds this file as an auxiliary crate before a dependent UI test uses it. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling. As an auxiliary crate, its direct consumers are sibling tests that compile it before running their main rustdoc case.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. The file has 1 lines, giving a compact UI-test surface for golden-output review.
