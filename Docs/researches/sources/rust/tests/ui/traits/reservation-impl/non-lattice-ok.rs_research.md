# Research: sources/rust/tests/ui/traits/reservation-impl/non-lattice-ok.rs

## Purpose

`sources/rust/tests/ui/traits/reservation-impl/non-lattice-ok.rs` is a Rust compiler UI test covering trait checking. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Check that a reservation impl does not force other impls to follow; a lattice discipline..

## Important APIs and Data Structures

Traits: `since`, `overlap`, `MyTrait`, `MyFrom`. Structs: `MySmaht`. Functions: `my_from`, `main`. Impl targets: `From<!> for T` impl. That impl conflicts`, `From<T> for T` impl. There a`, `From<!> for T` is basically a`, `From<T> for Smaht<T>` would require an `impl From<!> for Smaht<!>`,`, `MyTrait for !`, `MyFrom<!> for T`, `MyFrom<T> for T`, `MyFrom<T> for MySmaht<T>`. Crate/item attributes include `#![feature(rustc_attrs, never_type)]`, `#[rustc_reservation_impl="this impl is reserved"]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `my_from` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `From<!> for T` impl. That impl conflicts`, `From<T> for T` impl. There a`, `From<!> for T` is basically a`, `From<T> for Smaht<T>` would require an `impl From<!> for Smaht<!>`,`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: old next`) cause the same source to be compiled under multiple configurations.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/reservation-impl/non-lattice-ok.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `build-pass`; `revisions: old next`; `[next] compile-flags: -Znext-solver`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
