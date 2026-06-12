# Research: sources/rust/tests/ui/marker_trait_attr/overlap-marker-trait-with-static-lifetime.rs

## Purpose
This UI test documents marker trait attribute coherence for `overlap-marker-trait-with-static-lifetime.rs`. The file-level comments identify the scenario as: The trait solver cannot deal with ambiguous marker trait impls if there are lifetimes involved. As we must not special-case any regions this does not work, even with 'static. It belongs to the `marker_trait_attr` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`; traits: `solver`, `impls`, `Marker`. It contains 2 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Feature gates in play: `marker_trait_attr`.

## Control Flow
Trait definitions and impl blocks are lowered, marker-attribute validation runs, and coherence/overlap checks decide whether the annotated impl set is accepted or rejected. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: #[marker] traits, overlap checking, specialization, auto traits, and impl coherence.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/marker_trait_attr`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `known-bug: #89515`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Trait-solver, specialization, or coherence refactors can accidentally reject permitted marker overlap or accept unsound impl sets.

## Test/Build Signals
Signals: default UI compiletest expectations. Source length is 15 line(s).
