# Research: sources/rust/tests/ui/marker_trait_attr/marker-attribute-with-values.rs

## Purpose
This UI test documents marker trait attribute coherence for `marker-attribute-with-values.rs`, with emphasis on marker trait validation and overlapping impl behavior. It belongs to the `marker_trait_attr` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`; traits: `Marker1`, `Marker2`, `Marker3`. Feature gates in play: `marker_trait_attr`.

## Control Flow
Trait definitions and impl blocks are lowered, marker-attribute validation runs, and coherence/overlap checks decide whether the annotated impl set is accepted or rejected. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: #[marker] traits, overlap checking, specialization, auto traits, and impl coherence.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/marker_trait_attr`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Trait-solver, specialization, or coherence refactors can accidentally reject permitted marker overlap or accept unsound impl sets.

## Test/Build Signals
Signals: 3 annotated diagnostic expectation(s). Source length is 13 line(s). Representative expected diagnostics mention: malformed `marker` attribute; malformed `marker` attribute; malformed `marker` attribute.
