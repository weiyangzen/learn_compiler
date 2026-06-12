# Research: sources/rust/tests/ui/traits/next-solver/opaques/dont-remap-tait-substs.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/opaques/dont-remap-tait-substs.rs` is a Rust compiler UI test covering next-generation trait solver, opaque type handling. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Makes sure we don't prepopulate the MIR typeck of `define`; with `Foo<T, U> = T`, but instead, `Foo<B, A> = B`, so that. Compiler directives include `compile-flags: -Znext-solver`.

## Important APIs and Data Structures

Traits: `NeedsSend`. Type aliases: `Foo`. Functions: `define`, `main`. Impl targets: `NeedsSend<T> for T`. Crate/item attributes include `#![feature(type_alias_impl_trait)]`, `#[define_opaque(Foo)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `define` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `NeedsSend<T> for T`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/opaques/dont-remap-tait-substs.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `compile-flags: -Znext-solver`; `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
