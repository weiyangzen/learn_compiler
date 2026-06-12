# Research: sources/rust/tests/ui/traits/next-solver/opaques/duplicate-opaque-type-entries.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/opaques/duplicate-opaque-type-entries.rs` is a Rust compiler UI test covering next-generation trait solver, opaque type handling. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: This proves `foo<'a>: FnOnce() -> u32` and `foo<'1>: FnOnce() -> u32`,; We constrain both `opaque<'a>` and `opaque<'1>` to `u32`, resulting in.

## Important APIs and Data Structures

Traits: `Eq`, `ConstrainAndEq`. Type aliases: `uses`, `keys`. Functions: `constrain_and_eq`, `foo`. Impl targets: `Eq<T> for T`, `ConstrainAndEq<T> for U`. Crate/item attributes include `#![crate_type = "lib"]`.

## Control Flow

The test is driven mostly by item collection, well-formedness checking, trait selection, and normalization of item signatures or impl headers. Helper functions such as `constrain_and_eq`, `foo` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Eq<T> for T`, `ConstrainAndEq<T> for U`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: current next`) cause the same source to be compiled under multiple configurations. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/opaques/duplicate-opaque-type-entries.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`; `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
