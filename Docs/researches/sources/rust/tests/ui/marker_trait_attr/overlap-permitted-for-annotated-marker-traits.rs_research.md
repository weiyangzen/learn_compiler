# Research: sources/rust/tests/ui/marker_trait_attr/overlap-permitted-for-annotated-marker-traits.rs

## Purpose
This UI test documents marker trait attribute coherence for `overlap-permitted-for-annotated-marker-traits.rs`. The file-level comments identify the scenario as: Tests for RFC 1268: we allow overlapping impls of marker traits, that is, traits with #[marker]. In this case, a type `T` is `MyMarker` if it is either `Debug` or `Display`.. It belongs to the `marker_trait_attr` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `foo`, `main`; traits: `MyMarker`. It contains 2 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 5 macro invocation(s). Feature gates in play: `marker_trait_attr`.

## Control Flow
Trait definitions and impl blocks are lowered, marker-attribute validation runs, and coherence/overlap checks decide whether the annotated impl set is accepted or rejected. Entry points/functions present: `foo, main`.

## Dependencies
Explicit imports/extern crates: `std::fmt::{Debug, Display}`. Compiler subsystems involved: #[marker] traits, overlap checking, specialization, auto traits, and impl coherence.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/marker_trait_attr`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `run-pass`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Trait-solver, specialization, or coherence refactors can accidentally reject permitted marker overlap or accept unsound impl sets.

## Test/Build Signals
Signals: run-pass success. Source length is 28 line(s).
