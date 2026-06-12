# Research: sources/rust/tests/ui/marker_trait_attr/conflicting-send-impls-for-marker-trait-106755.rs

## Purpose
This UI test documents marker trait attribute coherence for `conflicting-send-impls-for-marker-trait-106755.rs`. The file-level comments identify the scenario as: https://github.com/rust-lang/rust/issues/106755. It belongs to the `marker_trait_attr` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`; structs: `TestType`, `it`; traits: `MyTrait`. It contains 5 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Feature gates in play: `negative_impls`, `marker_trait_attr`.

## Control Flow
Trait definitions and impl blocks are lowered, marker-attribute validation runs, and coherence/overlap checks decide whether the annotated impl set is accepted or rejected. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: #[marker] traits, overlap checking, specialization, auto traits, and impl coherence.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/marker_trait_attr`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Trait-solver, specialization, or coherence refactors can accidentally reject permitted marker overlap or accept unsound impl sets.

## Test/Build Signals
Signals: 4 annotated diagnostic expectation(s). Source length is 23 line(s). Representative expected diagnostics mention: found both positive and negative implementation; `!Send` impl requires `T: MyTrait` but the struct it is implemented for does not; conflicting implementations; `!Send` impls cannot be specialized.
