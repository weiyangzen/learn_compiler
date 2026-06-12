# Research: sources/rust/tests/ui/malformed/issue-107423-unused-delim-only-one-no-pair.rs

## Purpose
This UI test documents malformed syntax and attribute recovery for `issue-107423-unused-delim-only-one-no-pair.rs`. The file-level comments identify the scenario as: check that we don't generate a span that points beyond EOF. It belongs to the `malformed` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `a`.

## Control Flow
The parser/attribute pipeline intentionally receives malformed input and must recover far enough to emit the expected primary diagnostics without cascading into an ICE. Entry points/functions present: `a`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: parser, attribute validator, derive handling, lint-name parsing, and diagnostic recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/malformed`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Recovery changes can hide the intended primary error or introduce extra follow-on diagnostics.

## Test/Build Signals
Signals: 1 annotated diagnostic expectation(s). Source length is 5 line(s). Representative expected diagnostics mention: this file contains an unclosed delimiter.
