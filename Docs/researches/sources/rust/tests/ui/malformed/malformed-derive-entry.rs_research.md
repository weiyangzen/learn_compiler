# Research: sources/rust/tests/ui/malformed/malformed-derive-entry.rs

## Purpose
This UI test documents malformed syntax and attribute recovery for `malformed-derive-entry.rs`, with emphasis on malformed derive attribute handling. It belongs to the `malformed` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`; structs: `Test1`, `Test2`, `Test4`; traits: `bound`.

## Control Flow
The parser/attribute pipeline intentionally receives malformed input and must recover far enough to emit the expected primary diagnostics without cascading into an ICE. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: parser, attribute validator, derive handling, lint-name parsing, and diagnostic recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/malformed`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Recovery changes can hide the intended primary error or introduce extra follow-on diagnostics.

## Test/Build Signals
Signals: 5 annotated diagnostic expectation(s). Source length is 15 line(s). Representative expected diagnostics mention: : traits in `#[derive(...)]` don't accept arguments; : the trait bound; : traits in `#[derive(...)]` don't accept values; : the trait bound.
