# Research: sources/rust/tests/ui/traits/normalize/pointee-normalize-equate.rs

## Purpose

`sources/rust/tests/ui/traits/normalize/pointee-normalize-equate.rs` is a Rust compiler UI test covering associated type normalization, unsizing and pointee metadata. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: normalize `Wrapper<T>::Metadata` -> `T::Metadata`; normalize `Wrapper<T>::Metadata` -> `T::Metadata` -> `()`.

## Important APIs and Data Structures

Traits: `Project`. Structs: `Wrapper`, `WrapperProject`. Type aliases: `Assoc`. Constants: `T`, `U`, `Wrapper`, `WrapperProject`, `str`. Functions: `cast_same_meta`, `wrapper_to_tail`, `wrapper_to_unit`, `wrapper_project_tail`, `wrapper_project_unit`, `sized_slice`, `main`. Imports reference `std::ptr::{self, Pointee}`. Crate/item attributes include `#![feature(ptr_metadata)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `cast_same_meta`, `wrapper_to_tail`, `wrapper_to_unit`, `wrapper_project_tail`, `wrapper_project_unit`, `sized_slice` provide the concrete obligation sites. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::ptr::{self, Pointee}`. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: old next`) cause the same source to be compiled under multiple configurations.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/normalize/pointee-normalize-equate.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `check-pass`; `revisions: old next`; `[next] compile-flags: -Znext-solver`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
