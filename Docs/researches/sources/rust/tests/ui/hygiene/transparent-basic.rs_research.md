# Research: sources/rust/tests/ui/hygiene/transparent-basic.rs

## Purpose
`$crate::S` inside the macro resolves to `S` from this crate. It belongs to the `macro and name-resolution hygiene` cluster and exercises syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of macros `legacy!`; structs `S`; functions `legacy_interaction1`, `check_dollar_crate`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(decl_macro, rustc_attrs)]`, `#[rustc_macro_transparency = "transparent"]`, `#[rustc_macro_transparency = "transparent"]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `binding!`, `legacy!`, `dollar_crate!`, `label!`.
- Compiletest first builds the declared auxiliary crate(s), then compiles this file against those exported names or macros.

## Dependencies
- auxiliary crate(s) from directives: `transparent-basic.rs`
- explicit `extern crate` imports: `transparent_basic`
- unstable feature gates: `decl_macro, rustc_attrs`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution.
- Its integration contract includes the named auxiliary crate(s), so exported macro hygiene or item identity across crate boundaries is part of the test surface.

## Risks
- Compiler changes around syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Cross-crate fixtures are sensitive to crate names, exported macro contexts, and the order in which compiletest builds support crates.

## Test and Build Signals
- Compiletest directives present: `//@ check-pass`, `//@ aux-build:transparent-basic.rs`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `43` line(s), `3` function(s), `0` trait(s), `0` impl block(s), and `1` macro definition(s).
