# Research: sources/rust/tests/ui/traits/object/ambiguity-vtable-segfault.rs

## Purpose

`sources/rust/tests/ui/traits/object/ambiguity-vtable-segfault.rs` is a Rust compiler UI test covering trait object semantics. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: In this example below, we have two overlapping candidates for `dyn Q: Q`.; Specifically, the user written impl for `<dyn Q as Mirror>::Assoc` and the.

## Important APIs and Data Structures

Traits: `Mirror`, `Q`. Type aliases: `Assoc`. Functions: `q`, `foo`, `main`. Impl targets: `Mirror for T`, `Q for i32`, `Q for <dyn Q as Mirror>::Assoc where Self: 'static`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `q`, `foo` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Mirror for T`, `Q for i32`, `Q for <dyn Q as Mirror>::Assoc where Self: 'static`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/object/ambiguity-vtable-segfault.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `run-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
