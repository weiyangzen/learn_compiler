# Research: sources/rust/tests/ui/marker_trait_attr/override-item-on-marker-trait.rs

## Purpose
This UI test documents marker trait attribute coherence for `override-item-on-marker-trait.rs`, with emphasis on marker trait validation and overlapping impl behavior. It belongs to the `marker_trait_attr` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `do_something`, `main`; structs: `OverrideConst`, `OverrideFn`; traits: `Marker`. It contains 2 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 2 macro invocation(s). Feature gates in play: `marker_trait_attr`.

## Control Flow
Trait definitions and impl blocks are lowered, marker-attribute validation runs, and coherence/overlap checks decide whether the annotated impl set is accepted or rejected. Entry points/functions present: `do_something, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: #[marker] traits, overlap checking, specialization, auto traits, and impl coherence.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/marker_trait_attr`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Trait-solver, specialization, or coherence refactors can accidentally reject permitted marker overlap or accept unsound impl sets.

## Test/Build Signals
Signals: 4 annotated diagnostic expectation(s). Source length is 26 line(s). Representative expected diagnostics mention: marker traits cannot have associated items; marker traits cannot have associated items; impls for marker traits cannot contain items; impls for marker traits cannot contain items.
