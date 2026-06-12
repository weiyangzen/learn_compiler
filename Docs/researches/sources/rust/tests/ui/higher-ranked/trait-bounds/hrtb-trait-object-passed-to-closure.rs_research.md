# Research: sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-trait-object-passed-to-closure.rs

## Purpose
Test that `&PrinterSupport`, which is really short for `&'a PrinterSupport<'b>`, gets properly expanded when it appears in a closure type. This used to result in messed up De Bruijn indices. It belongs to the `higher-ranked trait bounds` cluster and exercises HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior. The compiletest mode is `run-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `PrinterSupport`; structs `NoAnn`; functions `ast_map`, `foo`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![allow(dead_code)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior.

## Risks
- Compiler changes around HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.

## Test and Build Signals
- Compiletest directives present: `//@ run-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `24` line(s), `3` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
