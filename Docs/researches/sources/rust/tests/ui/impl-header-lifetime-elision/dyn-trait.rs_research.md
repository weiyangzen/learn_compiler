# Research: sources/rust/tests/ui/impl-header-lifetime-elision/dyn-trait.rs

## Purpose
Test that `impl MyTrait<'_> for &i32` is equivalent to `impl<'a, 'b> MyTrait<'a> for &'b i32`. It belongs to the `impl-header lifetime elision` cluster and exercises elided and placeholder lifetimes in inherent impls, trait impls, paths, references, and dyn trait headers. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `StaticTrait`, `NotStaticTrait`, `TraitWithLifetime`; functions `static_val`, `with_dyn_debug_static`, `not_static_val`, `with_dyn_debug_not_static`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `4` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![allow(warnings)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `1` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- notable `use` paths include `std::fmt::Debug`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with elided and placeholder lifetimes in inherent impls, trait impls, paths, references, and dyn trait headers.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around elided and placeholder lifetimes in inherent impls, trait impls, paths, references, and dyn trait headers can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR borrowed data escapes outside of function`.
- Local metrics: `36` line(s), `5` function(s), `3` trait(s), `0` impl block(s), and `0` macro definition(s).
