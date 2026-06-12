# Research: sources/rust/tests/ui/traits/project-modulo-regions.rs

## Purpose

`sources/rust/tests/ui/traits/project-modulo-regions.rs` is a Rust compiler UI test covering trait checking. It is structured as a UI regression test for the trait system/type checker rather than as reusable library code. The source comments call out: Tests that `EvaluatedToOkModuloRegions` from a projection sub-obligation; is correctly propagated.

## Important APIs and Data Structures

Traits: `MyTrait`, `predicate`, `HelperTrait`. Structs: `MyStruct`, `Bar`, `Helper`. Type aliases: `Assoc`. Functions: `test`, `foo`, `main`. Impl targets: `MyTrait for MyStruct`, `MyTrait for Bar where for<'b> &'b (): 'b`, `MyTrait for Ba`, `HelperTrait for Helper where <MyStruct as MyTrait>::Assoc: Sized`. Crate/item attributes include `#![feature(rustc_attrs)]`, `#[cfg(with_clause)]`, `#[cfg(without_clause)]`, `#[rustc_evaluate_where_clauses]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `test`, `foo` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `MyTrait for MyStruct`, `MyTrait for Bar where for<'b> &'b (): 'b`, `MyTrait for Ba`, `HelperTrait for Helper where <MyStruct as MyTrait>::Assoc: Sized`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: with_clause without_clause`) cause the same source to be compiled under multiple configurations.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/project-modulo-regions.rs`: UI regression test with no inline diagnostic-count annotations. Relevant directives: `revisions: with_clause without_clause`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
