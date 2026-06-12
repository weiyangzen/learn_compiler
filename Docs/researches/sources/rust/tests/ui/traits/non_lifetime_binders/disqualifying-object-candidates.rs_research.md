# Research: sources/rust/tests/ui/traits/non_lifetime_binders/disqualifying-object-candidates.rs

## Purpose

`sources/rust/tests/ui/traits/non_lifetime_binders/disqualifying-object-candidates.rs` is a Rust compiler UI test covering trait object semantics, non-lifetime binders. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: We take `<() as Foo>::Bar<T>: Sized` and normalize it under the where clause; of `for<S> <() as Foo>::Bar<S> = i32`. This gives us back `i32: Send` with.

## Important APIs and Data Structures

Traits: `Foo`. Type aliases: `Bar`. Functions: `main`. Impl targets: `Foo for ()`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. The impl blocks create candidate selection paths and associated obligations for `Foo for ()`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. It is part of the non-lifetime-binders corpus and exercises parser, HIR lowering, and trait-solver handling of higher-ranked type/const binders.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/non_lifetime_binders/disqualifying-object-candidates.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
