# Research: sources/rust/tests/ui/impl-trait/erased-regions-in-hidden-ty.rs

## Purpose
Make sure that the compiler can handle `ReErased` in the hidden type of an opaque. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of functions `foo`, `bar`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `2` `impl Trait`-style occurrence(s), `1` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `1` closure literal(s).
- Crate/item attributes steer the test through `#![feature(rustc_attrs)]`, `#![rustc_dump_hidden_type_of_opaques]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `vec!`.
- The negative path is explicit: `2` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- unstable feature gates: `rustc_attrs`
- compile flags: `-Zverbose-internals`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.
- Range-pattern tests can regress through parser recovery, pattern usefulness, exhaustiveness, or integer/float boundary handling.

## Test and Build Signals
- Compiletest directives present: `//@ revisions: current next`, `//@ ignore-compare-mode-next-solver (explicit revisions)`, `//@ compile-flags: -Zverbose-internals`, `//@[next] compile-flags: -Znext-solver`, `//@ normalize-stderr: "DefId\([^\)]+\)" -> "DefId(..)"`.
- Expected diagnostics include: `ERROR '{erased}>::{closure#0} closure_kind_ty=i8 closure_sig_as_fn_ptr_ty=extern "rust-call" fn(()) upvar_tys=()}`; `ERROR , ['{erased}])`.
- Local metrics: `24` line(s), `3` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
