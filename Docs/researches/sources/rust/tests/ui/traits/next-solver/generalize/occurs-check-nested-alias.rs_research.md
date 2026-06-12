# Research: sources/rust/tests/ui/traits/next-solver/generalize/occurs-check-nested-alias.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/generalize/occurs-check-nested-alias.rs` is a Rust compiler UI test covering next-generation trait solver. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: case 3 of https://github.com/rust-lang/trait-system-refactor-initiative/issues/8.; Instantiating `?u` with `<<?t as Id<?u>>::Id as Unnormalizable>::Assoc` would.

## Important APIs and Data Structures

Traits: `Unnormalizable`, `Id`. Structs: `Inv`. Type aliases: `Assoc`, `Id`. Functions: `unconstrained`, `create`, `foo`. Impl targets: `Id<U> for T`. Crate/item attributes include `#![crate_type = "lib"]`, `#![allow(unused)]`.

## Control Flow

The test is driven mostly by item collection, well-formedness checking, trait selection, and normalization of item signatures or impl headers. Helper functions such as `unconstrained`, `create`, `foo` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Id<U> for T`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: old next`) cause the same source to be compiled under multiple configurations. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/generalize/occurs-check-nested-alias.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `revisions: old next`; `[next] compile-flags: -Znext-solver`; `ignore-compare-mode-next-solver (explicit revisions)`; `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
