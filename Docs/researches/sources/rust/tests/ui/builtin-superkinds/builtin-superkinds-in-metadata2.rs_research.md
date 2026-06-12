# Research: sources/rust/tests/ui/builtin-superkinds/builtin-superkinds-in-metadata2.rs

## Purpose
`sources/rust/tests/ui/builtin-superkinds/builtin-superkinds-in-metadata2.rs` is a check-pass test that must type-check without emitting diagnostics for built-in supertrait/superkind bounds such as `Send`, `Sync`, and transitive trait metadata. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Tests (correct) usage of trait super-builtin-kinds cross-crate."

## Important APIs/Data Structures
- Local functions and entry points: `main`.
- Local data structures and aliases: `X`, `super`.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Trait definitions, implementations, and calls encode the superkind requirement; compilation succeeds or fails depending on whether the bound is propagated through metadata and type parameters.

## Dependencies
imported crates/modules: `trait_superkinds_in_metadata`, `trait_superkinds_in_metadata::{RequiresRequiresShareAndSend, RequiresShare}`, `trait_superkinds_in_metadata::RequiresCopy`, `std::marker`; auxiliary crates: `trait_superkinds_in_metadata.rs`; crate attributes: `#![allow(unused_imports)]`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets trait selection, auto-trait/builtin-bound propagation, metadata loading for auxiliary crates, and object/type-parameter capability checks. Directives present here: `check-pass`, `aux-build:trait_superkinds_in_metadata.rs`.

## Risks
- Trait-bound tests can silently lose coverage if helper traits become trivially implemented or if metadata expectations are no longer exercised.

## Test/Build Signals
- Compiletest mode/directives: `check-pass`.
- No inline error annotations are present; success is signaled by clean checking, building, or execution.
- Auxiliary builds: `trait_superkinds_in_metadata.rs`.
