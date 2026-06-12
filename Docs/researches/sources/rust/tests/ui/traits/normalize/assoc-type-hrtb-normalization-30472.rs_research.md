# Research: sources/rust/tests/ui/traits/normalize/assoc-type-hrtb-normalization-30472.rs

## Purpose

`sources/rust/tests/ui/traits/normalize/assoc-type-hrtb-normalization-30472.rs` is a Rust compiler UI test covering associated type normalization. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: ! Tests that associated type projections normalize properly in the presence of HRTBs.; ! Original issue: <https://github.com/rust-lang/rust/issues/30472>.

## Important APIs and Data Structures

Traits: `MyFrom`, `MyInto`, `A`, `B`. Structs: `M`. Type aliases: `projections`, `T`, `U`, `mismatch`. Functions: `main`. Impl targets: `MyFrom<T> for T`, `MyInto<U> for T where U: MyFrom<T>`, `A<'self_> for M`, `B for M`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. The impl blocks create candidate selection paths and associated obligations for `MyFrom<T> for T`, `MyInto<U> for T where U: MyFrom<T>`, `A<'self_> for M`, `B for M`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/normalize/assoc-type-hrtb-normalization-30472.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
