# Research: sources/rust/tests/ui/traits/trait-upcasting/illegal-upcast-to-impl-opaque.rs

## Purpose

`sources/rust/tests/ui/traits/trait-upcasting/illegal-upcast-to-impl-opaque.rs` is a Rust compiler UI test covering opaque type handling, trait-object upcasting, trait object semantics. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code.

## Important APIs and Data Structures

Traits: `Super`, `Sub`. Type aliases: `Assoc`. Functions: `illegal`, `main`. Impl targets: `Super for T`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `illegal` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Super for T`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: current next`) cause the same source to be compiled under multiple configurations. It is part of the trait-upcasting corpus and checks vtable coercion, object-safety, or diagnostic behavior at trait-object coercion sites.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/trait-upcasting/illegal-upcast-to-impl-opaque.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `revisions: current next`; `[next] compile-flags: -Znext-solver`; `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
