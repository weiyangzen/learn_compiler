# Research: sources/rust/tests/ui/traits/next-solver/normalization-shadowing/is-global-norm-binius_field-regression.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/normalization-shadowing/is-global-norm-binius_field-regression.rs` is a Rust compiler UI test covering next-generation trait solver, associated type normalization. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: One of the minimizations from trait-system-refactor-initiative#257 which ended up; getting fixed by #153614. It seems somewhat likely that this is somewhat.

## Important APIs and Data Structures

Traits: `Field`, `PackScalar`, `PackedField`, `UnderlierType`, `HasUnderlier`, `PackedTransformationFactory`, `TaggedPackedTransformationFactory`. Structs: `MyField`, `PackedPrimitiveType`. Type aliases: `Packed`, `Scalar`, `Underlier`. Functions: `main`. Impl targets: `HasUnderlier for U`, `UnderlierType for u8`, `Field for MyField`, `HasUnderlier for MyField`, `PackScalar<F> for u8`, `PackedField for PackedPrimitiveType<Scalar>`, `PackedTransformationFactory<OP> for PackedPrimitiveType<MyField>`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. The impl blocks create candidate selection paths and associated obligations for `HasUnderlier for U`, `UnderlierType for u8`, `Field for MyField`, `HasUnderlier for MyField`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: current next`) cause the same source to be compiled under multiple configurations. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/normalization-shadowing/is-global-norm-binius_field-regression.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`; `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
