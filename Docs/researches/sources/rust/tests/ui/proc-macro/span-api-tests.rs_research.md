# Research: sources/rust/tests/ui/proc-macro/span-api-tests.rs
## Purpose
This file is a proc-macro UI regression test for `span api tests`. It expected to compile and run; uses an auxiliary crate. The leading source comment notes: `reemit change the span to be that of the call site`.

## Important APIs/Data Structures
- declares `say_hello`
- declares `main`

## Control Flow
- The file drives behavior through main function, assertions, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate span_test_macros;`
- imports `extern crate span_api_tests;`
- imports `use span_api_tests::{reemit, assert_local_file, macro_stringify};`
- compiletest directive `//@ aux-build:span-test-macros.rs`
- compiletest directive `//@ compile-flags: -Ztranslate-remapped-path-to-local-path=yes`
- compiletest directive `//@ ignore-backends: gcc`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Links to auxiliary build crate(s): `span-test-macros.rs`.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Directive signal: `//@ proc-macro: span-api-tests.rs`
- Directive signal: `//@ aux-build:span-test-macros.rs`
- Directive signal: `//@ compile-flags: -Ztranslate-remapped-path-to-local-path=yes`
- Directive signal: `//@ ignore-backends: gcc`
- Source size: 60 lines; non-comment Rust tokens are present in this listed file only.
