# Research: sources/rust/tests/ui/malformed/ignore-with-lint-name.rs

## Purpose
This UI test documents malformed syntax and attribute recovery for `ignore-with-lint-name.rs` and locks in diagnostics such as valid forms for the attribute are `#[ignore = "reason"]` and `#[ignore]`; if you meant to silence a warning, consider using #![allow(clippy::single_match)] or.... It belongs to the `malformed` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`. Important syntactic data under test: 1 macro invocation(s).

## Control Flow
The parser/attribute pipeline intentionally receives malformed input and must recover far enough to emit the expected primary diagnostics without cascading into an ICE. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: parser, attribute validator, derive handling, lint-name parsing, and diagnostic recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/malformed`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Recovery changes can hide the intended primary error or introduce extra follow-on diagnostics.

## Test/Build Signals
Signals: 3 annotated diagnostic expectation(s). Source length is 7 line(s). Representative expected diagnostics mention: valid forms for the attribute are `#[ignore = "reason"]` and `#[ignore]`; if you meant to silence a warning, consider using #![allow(clippy::single_match)] or #![expect(clippy::single_match)]; this was previously....
