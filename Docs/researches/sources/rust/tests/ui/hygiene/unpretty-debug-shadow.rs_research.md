# Research: sources/rust/tests/ui/hygiene/unpretty-debug-shadow.rs

## Purpose
Regression test for token hygiene annotations in -Zunpretty=expanded,hygiene Previously, tokens in macro_rules! bodies were missing hygiene annotations, making it impossible to see how a macro's reference to a shadowed variable is distinguished from the shadowing binding. Don't break whenever Symbol numbering changes. It belongs to the `macro and name-resolution hygiene` cluster and exercises syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of macros `use_x!`; functions `f`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(no_core)]`, `#![no_core]`.

## Control Flow
- There is no required runtime entry path; the harness compiles or checks the item graph and validates success or annotated diagnostics.
- Macro expansion is part of the flow; notable invocation names include `use_x!`.

## Dependencies
- unstable feature gates: `no_core`
- compile flags: `-Zunpretty=expanded,hygiene`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution.

## Risks
- Compiler changes around syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.

## Test and Build Signals
- Compiletest directives present: `//@ check-pass`, `//@ compile-flags: -Zunpretty=expanded,hygiene`, `//@ normalize-stdout: "\d+#" -> "0#"`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `20` line(s), `1` function(s), `0` trait(s), `0` impl block(s), and `1` macro definition(s).
