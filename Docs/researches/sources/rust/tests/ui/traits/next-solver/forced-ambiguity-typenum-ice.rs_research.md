# Research: sources/rust/tests/ui/traits/next-solver/forced-ambiguity-typenum-ice.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/forced-ambiguity-typenum-ice.rs` is a Rust compiler UI test covering next-generation trait solver. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Regression test for trait-system-refactor-initiative#105. We previously encountered; an ICE in typenum as `forced_ambiguity` failed. While this test no longer causes. Compiler directives include `compile-flags: -Znext-solver`.

## Important APIs and Data Structures

Traits: `Sub`, `Op`, `OpIf`, `Compute`. Structs: `UInt`, `B1`. Type aliases: `Output`. Functions: `op`, `repro`, `main`. Impl targets: `Sub<B1> for UInt<UInt<U, B>, B1>`, `Sub<B1> for UInt<U, ()>`, `Op<N, UInt<Ur, Br>, I> for ()`, `OpIf<N, R, UInt<Ui, Bi>> for ()`, `OpIf<N, R, ()> for () where R: Sub<N>`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `op`, `repro` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Sub<B1> for UInt<UInt<U, B>, B1>`, `Sub<B1> for UInt<U, ()>`, `Op<N, UInt<Ur, Br>, I> for ()`, `OpIf<N, R, UInt<Ui, Bi>> for ()`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/forced-ambiguity-typenum-ice.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `compile-flags: -Znext-solver`; `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
