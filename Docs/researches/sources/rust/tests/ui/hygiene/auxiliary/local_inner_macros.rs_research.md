# Research: sources/rust/tests/ui/hygiene/auxiliary/local_inner_macros.rs

## Purpose
This file is a compiletest UI test Rust UI test for macro hygiene auxiliary crate. It belongs to the `macro hygiene auxiliary crate` cluster and exercises exported macros, items, and cross-crate definitions consumed by hygiene UI tests. The compiletest mode is `compiletest UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of macros `helper1!`, `helper2!`, `public_macro!`, `public_macro_dynamic!`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#[macro_export]`, `#[macro_export(local_inner_macros)]`, `#[macro_export(local_inner_macros)]`, `#[macro_export(local_inner_macros)]`.

## Control Flow
- Control is driven by compiletest loading this source as a focused crate.
- Macro expansion is part of the flow; notable invocation names include `helper1!`, `helper2!`, `helper!`.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with exported macros, items, and cross-crate definitions consumed by hygiene UI tests.
- As an auxiliary source, this file is intended to be built as support code for sibling UI tests rather than as a primary diagnostic fixture.

## Risks
- Compiler changes around exported macros, items, and cross-crate definitions consumed by hygiene UI tests can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Cross-crate fixtures are sensitive to crate names, exported macro contexts, and the order in which compiletest builds support crates.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `19` line(s), `0` function(s), `0` trait(s), `0` impl block(s), and `4` macro definition(s).
