# Research: sources/rust/tests/ui/traits/pointee-tail-is-generic.rs

## Purpose

`sources/rust/tests/ui/traits/pointee-tail-is-generic.rs` is a Rust compiler UI test covering unsizing and pointee metadata. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: type parameter T is known to be sized; tail of ADT (which is a type param) is known to be sized.

## Important APIs and Data Structures

Type aliases: `Opaque`, `parameter`, `param`, `is`. Functions: `opaque`, `a`, `a2`, `is_thin`, `main`. Crate/item attributes include `#![feature(ptr_metadata)]`, `#![feature(type_alias_impl_trait)]`, `#[define_opaque(Opaque)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `opaque`, `a`, `a2`, `is_thin` provide the concrete obligation sites.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/pointee-tail-is-generic.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `check-pass`; `edition:2018`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
