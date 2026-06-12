# Research: sources/rust/tests/ui/traits/static-method-overwriting.rs

## Purpose

`sources/rust/tests/ui/traits/static-method-overwriting.rs` is a Rust compiler UI test covering method lookup. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code.

## Important APIs and Data Structures

Traits: `HasNew`. Structs: `Foo`, `Bar`. Functions: `new`, `main`. Impl targets: `crate::base::HasNew for Foo`, `crate::base::HasNew for Ba`. Crate/item attributes include `#![allow(dead_code)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `new` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `crate::base::HasNew for Foo`, `crate::base::HasNew for Ba`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/static-method-overwriting.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `run-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
