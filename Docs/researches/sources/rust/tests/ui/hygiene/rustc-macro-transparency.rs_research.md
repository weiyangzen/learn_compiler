# Research: sources/rust/tests/ui/hygiene/rustc-macro-transparency.rs

## Purpose
This file is a diagnostic UI test Rust UI test for macro and name-resolution hygiene. It belongs to the `macro and name-resolution hygiene` cluster and exercises syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of structs `Transparent`, `SemiOpaque`, `Opaque`; functions `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(decl_macro, rustc_attrs)]`, `#[rustc_macro_transparency = "transparent"]`, `#[rustc_macro_transparency = "semiopaque"]`, `#[rustc_macro_transparency = "opaque"]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `transparent!`, `semiopaque!`, `opaque!`.

## Dependencies
- unstable feature gates: `decl_macro, rustc_attrs`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution.

## Risks
- Compiler changes around syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `31` line(s), `1` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
