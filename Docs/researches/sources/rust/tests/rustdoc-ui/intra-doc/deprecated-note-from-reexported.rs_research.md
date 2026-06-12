# Research: sources/rust/tests/rustdoc-ui/intra-doc/deprecated-note-from-reexported.rs

## Purpose
This source is a intra-doc link resolution test focused on deprecated note from reexported. The file contains 1 documentation-comment lines, so rustdoc parsing of comments is central to the case.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `fn define_sql_function`, `mod bar`, `fn sql_function_proc`, `struct Env`, `impl Env`, `fn try_invoke`, `mod fuzz_test_helpers`, `fn fuzz_catch_panic`.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`, `#[doc(inline)`, `#[deprecated(note = "Use [\`define_sql_function\``, `#[deprecated(note = "use [Env::try_invoke`.
Documented links or markdown references include `[doc(inline)]`.
Representative first code token: `#[doc(inline)]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn define_sql_function`, `mod bar`, `fn sql_function_proc`, `struct Env`, `impl Env`, `fn try_invoke`, `mod fuzz_test_helpers`, `fn fuzz_catch_panic`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
Rust dependencies/imports visible in the source include `pub use bar::sql_function_proc as sql_function;`, `pub use fuzz_test_helpers::*;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`, `#[doc(inline)`, `#[deprecated(note = "Use [\`define_sql_function\``, `#[deprecated(note = "use [Env::try_invoke`. The file has 33 lines, giving a compact UI-test surface for golden-output review.
