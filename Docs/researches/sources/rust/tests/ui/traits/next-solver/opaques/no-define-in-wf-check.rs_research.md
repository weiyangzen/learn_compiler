# Research: sources/rust/tests/ui/traits/next-solver/opaques/no-define-in-wf-check.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/opaques/no-define-in-wf-check.rs` is a Rust compiler UI test covering next-generation trait solver, opaque type handling. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Regression test for trait-system-refactor-initiative#106. We previously; tried to define other opaques while checking that opaques are well-formed..

## Important APIs and Data Structures

Traits: `Something`, `Trait`. Type aliases: `Tait1`, `Tait2`, `Assoc`. Functions: `foo`, `main`. Impl targets: `Something<U> for T`, `Trait<U> for T`. Crate/item attributes include `#![feature(type_alias_impl_trait)]`, `#[define_opaque(Tait1)]`, `#[define_opaque(Tait1, Tait2)]`, `#[define_opaque(Tait1, Tait2)]`, `#[define_opaque(Tait1, Tait2)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `foo` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Something<U> for T`, `Trait<U> for T`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: current next`) cause the same source to be compiled under multiple configurations. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/opaques/no-define-in-wf-check.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`; `[next] check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
