# Research: sources/rust/tests/ui/marker_trait_attr/overlapping-impl-1-modulo-regions.rs

## Purpose
This UI test documents marker trait attribute coherence for `overlapping-impl-1-modulo-regions.rs`. The file-level comments identify the scenario as: While the `T: Copy` is always applicable when checking that the impl `impl<T: Copy> F for T {}` is well formed, the old trait solver can only approximate this by checking. It belongs to the `marker_trait_attr` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`; traits: `solver`, `F`. It contains 4 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Feature gates in play: `marker_trait_attr`.

## Control Flow
Trait definitions and impl blocks are lowered, marker-attribute validation runs, and coherence/overlap checks decide whether the annotated impl set is accepted or rejected. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: #[marker] traits, overlap checking, specialization, auto traits, and impl coherence.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/marker_trait_attr`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `known-bug: #109481`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Trait-solver, specialization, or coherence refactors can accidentally reject permitted marker overlap or accept unsound impl sets.

## Test/Build Signals
Signals: default UI compiletest expectations. Source length is 18 line(s).
