# Research: sources/rust/tests/ui/traits/next-solver/non-wf-candidate-behind-stalled-coroutine-2.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/non-wf-candidate-behind-stalled-coroutine-2.rs` is a Rust compiler UI test covering next-generation trait solver, trait object semantics, async/coroutine obligations. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Regression test for <https://github.com/rust-lang/trait-system-refactor-initiative/issues/251>.; This previously caused an ICE due to a non–well-formed opaque type.

## Important APIs and Data Structures

Traits: `Access`, `AccessDyn`, `Stream`, `impl`. Type aliases: `is`, `Reader`. Functions: `read`, `poll_next`, `impl`, `is_dyn_send`, `main`. Impl targets: `Access for dyn AccessDyn`, `Stream for ()`. Imports reference `std::future::Future`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `read`, `poll_next`, `impl`, `is_dyn_send` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Access for dyn AccessDyn`, `Stream for ()`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::future::Future`. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: current next`) cause the same source to be compiled under multiple configurations. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/non-wf-candidate-behind-stalled-coroutine-2.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `check-pass`; `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`; `edition: 2021`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
