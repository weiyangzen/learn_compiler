# Research: sources/rust/tests/ui/malformed/issue-69341-malformed-derive-inert.rs

## Purpose
This UI test documents malformed syntax and attribute recovery for `issue-69341-malformed-derive-inert.rs`, with emphasis on malformed derive attribute handling. It belongs to the `malformed` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include macros: `attribute`, `path`; functions: `main`; structs: `CLI`.

## Control Flow
The parser/attribute pipeline intentionally receives malformed input and must recover far enough to emit the expected primary diagnostics without cascading into an ICE. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: parser, attribute validator, derive handling, lint-name parsing, and diagnostic recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/malformed`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Recovery changes can hide the intended primary error or introduce extra follow-on diagnostics.

## Test/Build Signals
Signals: 1 annotated diagnostic expectation(s). Source length is 7 line(s). Representative expected diagnostics mention: expected non-macro attribute, found attribute macro.
