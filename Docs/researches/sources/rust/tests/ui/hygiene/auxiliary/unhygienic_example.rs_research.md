# Research: sources/rust/tests/ui/hygiene/auxiliary/unhygienic_example.rs

## Purpose
(1) unhygienic: depends on `my_crate` in the crate root at the invocation site. It belongs to the `macro hygiene auxiliary crate` cluster and exercises exported macros, items, and cross-crate definitions consumed by hygiene UI tests. The compiletest mode is `compiletest UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of macros `unhygienic_macro!`; functions `g`, `test_unhygienic`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![crate_type = "lib"]`, `#[macro_export]`, `#[allow(unused)]`.

## Control Flow
- Control is driven by compiletest loading this source as a focused crate.
- Macro expansion is part of the flow; notable invocation names include `unhygienic_macro!`.

## Dependencies
- explicit `extern crate` imports: `my_crate`
- notable `use` paths include `my_crate::f`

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
- Local metrics: `27` line(s), `2` function(s), `0` trait(s), `0` impl block(s), and `1` macro definition(s).
