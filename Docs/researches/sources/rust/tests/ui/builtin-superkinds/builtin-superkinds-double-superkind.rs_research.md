# Research: sources/rust/tests/ui/builtin-superkinds/builtin-superkinds-double-superkind.rs

## Purpose
`sources/rust/tests/ui/builtin-superkinds/builtin-superkinds-double-superkind.rs` is a compile-fail UI test with inline expected diagnostics for built-in supertrait/superkind bounds such as `Send`, `Sync`, and transitive trait metadata. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Test for traits that inherit from multiple builtin kinds at once,"

## Important APIs/Data Structures
- Local functions and entry points: `main`.
- Local data structures and aliases: `Foo`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Trait definitions, implementations, and calls encode the superkind requirement; compilation succeeds or fails depending on whether the bound is propagated through metadata and type parameters. Expected diagnostics include 2 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets trait selection, auto-trait/builtin-bound propagation, metadata loading for auxiliary crates, and object/type-parameter capability checks.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Trait-bound tests can silently lose coverage if helper traits become trivially implemented or if metadata expectations are no longer exercised.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `T` cannot be sent between threads safely [E0277]`, `T` cannot be shared between threads safely [E0277]`.
- The file has no `//@` directives, so the surrounding UI test defaults carry the build behavior.
