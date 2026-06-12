# Research: sources/rust/tests/ui/traits/non-lifetime-via-dyn-builtin.rs

## Purpose

`sources/rust/tests/ui/traits/non-lifetime-via-dyn-builtin.rs` is a Rust compiler UI test covering trait object semantics, non-lifetime binders. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code.

## Important APIs and Data Structures

Constants: `B`. Functions: `trivial`, `main`. Crate/item attributes include `#![feature(non_lifetime_binders)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `trivial` provide the concrete obligation sites.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: current next`) cause the same source to be compiled under multiple configurations.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/non-lifetime-via-dyn-builtin.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`; `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
