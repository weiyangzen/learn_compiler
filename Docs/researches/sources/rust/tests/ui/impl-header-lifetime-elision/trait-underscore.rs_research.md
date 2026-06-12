# Research: sources/rust/tests/ui/impl-header-lifetime-elision/trait-underscore.rs

## Purpose
Test that `impl MyTrait<'_> for &i32` is equivalent to `impl<'a, 'b> MyTrait<'a> for &'b i32`. It belongs to the `impl-header lifetime elision` cluster and exercises elided and placeholder lifetimes in inherent impls, trait impls, paths, references, and dyn trait headers. The compiletest mode is `run-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `MyTrait`; functions `impls_my_trait`, `impls_my_trait_val`, `random_where_clause`, `main`.
- Language constructs counted in the file include `4` higher-ranked binder occurrence(s), `2` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![allow(warnings)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with elided and placeholder lifetimes in inherent impls, trait impls, paths, references, and dyn trait headers.

## Risks
- Compiler changes around elided and placeholder lifetimes in inherent impls, trait impls, paths, references, and dyn trait headers can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- Compiletest directives present: `//@ run-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `35` line(s), `4` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
