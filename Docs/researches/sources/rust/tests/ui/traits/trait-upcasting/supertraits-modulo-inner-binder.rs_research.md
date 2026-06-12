# Research: sources/rust/tests/ui/traits/trait-upcasting/supertraits-modulo-inner-binder.rs

## Purpose

`sources/rust/tests/ui/traits/trait-upcasting/supertraits-modulo-inner-binder.rs` is a Rust compiler UI test covering trait-object upcasting, trait object semantics. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: `Super<fn(&'static ())>` and `Super<for<'a> fn(&'a ())>` have different; vtables and we need to upcast to the latter!.

## Important APIs and Data Structures

Traits: `Super`, `HigherRanked`, `Unimplemented`, `Sub`. Functions: `call`, `main`. Impl targets: `Super<T> for ()`, `HigherRanked for for<'a> fn(&'a ())`, `HigherRanked for T`, `Sub for ()`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `call` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Super<T> for ()`, `HigherRanked for for<'a> fn(&'a ())`, `HigherRanked for T`, `Sub for ()`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. It is part of the trait-upcasting corpus and checks vtable coercion, object-safety, or diagnostic behavior at trait-object coercion sites.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/trait-upcasting/supertraits-modulo-inner-binder.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `run-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
