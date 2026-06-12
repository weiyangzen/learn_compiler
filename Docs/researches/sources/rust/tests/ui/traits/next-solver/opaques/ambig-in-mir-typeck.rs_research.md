# Research: sources/rust/tests/ui/traits/next-solver/opaques/ambig-in-mir-typeck.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/opaques/ambig-in-mir-typeck.rs` is a Rust compiler UI test covering next-generation trait solver, opaque type handling, trait object semantics. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Regression test for #132335. This previously ICE'd due to ambiguity; in MIR typeck.. Compiler directives include `compile-flags: -Znext-solver=globally --crate-type lib`.

## Important APIs and Data Structures

Traits: `Unit`. Type aliases: `lib`. Functions: `get_all_files_in_dir`. Impl targets: `Unit for ()`. Imports reference `core::future::Future`, `core::pin::Pin`.

## Control Flow

The test is driven mostly by item collection, well-formedness checking, trait selection, and normalization of item signatures or impl headers. Helper functions such as `get_all_files_in_dir` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Unit for ()`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `core::future::Future`, `core::pin::Pin`. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/opaques/ambig-in-mir-typeck.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `compile-flags: -Znext-solver=globally --crate-type lib`; `edition: 2018`; `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
