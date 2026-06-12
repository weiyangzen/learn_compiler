# Research: sources/rust/tests/ui/builtin-superkinds/builtin-superkinds-in-metadata.rs

## Purpose
`sources/rust/tests/ui/builtin-superkinds/builtin-superkinds-in-metadata.rs` is a compile-fail UI test with inline expected diagnostics for built-in supertrait/superkind bounds such as `Send`, `Sync`, and transitive trait metadata. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Test for traits inheriting from the builtin kinds cross-crate."

## Important APIs/Data Structures
- Local functions and entry points: `main`.
- Local data structures and aliases: `X`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Trait definitions, implementations, and calls encode the superkind requirement; compilation succeeds or fails depending on whether the bound is propagated through metadata and type parameters. Expected diagnostics include 1 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
imported crates/modules: `trait_superkinds_in_metadata`, `trait_superkinds_in_metadata::{RequiresRequiresShareAndSend, RequiresShare}`; auxiliary crates: `trait_superkinds_in_metadata.rs`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets trait selection, auto-trait/builtin-bound propagation, metadata loading for auxiliary crates, and object/type-parameter capability checks. Directives present here: `aux-build:trait_superkinds_in_metadata.rs`.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Trait-bound tests can silently lose coverage if helper traits become trivially implemented or if metadata expectations are no longer exercised.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `T` cannot be sent between threads safely [E0277]`.
- Auxiliary builds: `trait_superkinds_in_metadata.rs`.
