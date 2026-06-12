# Research: sources/rust/tests/rustdoc-ui/intra-doc/auxiliary/through-proc-macro-aux.rs

## Purpose
This source is a intra-doc link resolution test focused on through proc macro aux.
Key local themes: `intra-doc`, `rustdoc`, `proc_macro`.

## Important APIs and Data Structures
Primary declared Rust items are `fn first`, `fn second`.
Attributes shape the test surface: `#![crate_type = "proc-macro"`, `#![crate_name="some_macros"`, `#[proc_macro_attribute`.
Representative first code token: `extern crate proc_macro;`.

## Control Flow
Compiletest builds this file as an auxiliary crate before a dependent UI test uses it. The declared items (`fn first`, `fn second`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate proc_macro;`, `use proc_macro::TokenStream;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling. As an auxiliary crate, its direct consumers are sibling tests that compile it before running their main rustdoc case.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private. Proc-macro expansion crosses crate boundaries and can change spans or hygiene details.

## Test and Build Signals
Compiletest/rustdoc directives include `force-host`, `no-prefer-dynamic`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![crate_type = "proc-macro"`, `#![crate_name="some_macros"`, `#[proc_macro_attribute`. The file has 20 lines, giving a compact UI-test surface for golden-output review.
