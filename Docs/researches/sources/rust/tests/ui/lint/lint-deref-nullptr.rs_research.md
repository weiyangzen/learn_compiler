# Research: sources/rust/tests/ui/lint/lint-deref-nullptr.rs

## Purpose
lint-deref-nullptr.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises deref_nullptr using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- item attributes: #[derive(Clone, Copy)]
- referenced APIs/types: addr_of, addr_of_mut
- declared items: use std, struct Struct, struct Zst, fn f, fn main

## Control Flow
- Source-level flow centers on macro expansion, unsafe blocks or unsafe items, constant/static item handling.
- Key declarations encountered by the compiler include use std, struct Struct, struct Zst, fn f, fn main.
- The first diagnostic expectation is `//~^ ERROR dereferencing a null pointer`, anchoring the lint flow for this test.

## Dependencies
- imports: use std::ptr
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=8
