# Research: sources/rust/tests/ui/rust-2018/async-ident.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `async-ident`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `async`
- macro `foo`
- struct `Foo`
- impl block
- fn `main`
- macro `produces_async`
- macro `consumes_async`
- Attributes present: `#![allow(dead_code, unused_variables, unused_macro_rules, bad_style)]`, `#![deny(keyword_idents)]`, `#[macro_export]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.
- Async syntax or future construction is present, so edition parsing and lowered async forms participate in the test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2015`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2015`, `run-rustfix`.
- Inline diagnostic expectation markers: 28.
- Crate/item attributes influencing the build: `#![allow(dead_code, unused_variables, unused_macro_rules, bad_style)]`, `#![deny(keyword_idents)]`, `#[macro_export]`.
- Source size: 77 line(s), 1755 byte(s), from the listed file only.
