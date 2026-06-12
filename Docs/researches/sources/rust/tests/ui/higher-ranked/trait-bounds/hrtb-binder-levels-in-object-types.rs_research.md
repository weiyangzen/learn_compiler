# Research: sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-binder-levels-in-object-types.rs

## Purpose
Test that we handle binder levels in object types correctly. Initially, the reference to `'tcx` in the object type `&Typer<'tcx>` was getting an incorrect binder level, yielding weird compilation ICEs and so forth. It belongs to the `higher-ranked trait bounds` cluster and exercises HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior. The compiletest mode is `run-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Typer`; structs `Tcx`; functions `method`, `g`, `check_static_type`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![allow(dead_code)]`, `#![allow(unused_variables)]`.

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
- Local metrics: `28` line(s), `4` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
