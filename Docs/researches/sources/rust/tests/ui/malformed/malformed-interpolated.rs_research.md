# Research: sources/rust/tests/ui/malformed/malformed-interpolated.rs

## Purpose
This UI test documents malformed syntax and attribute recovery for `malformed-interpolated.rs` and locks in diagnostics such as suffixed literals are not allowed in attributes; attribute value must be a literal; attribute value must be a literal. It belongs to the `malformed` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include macros: `check`; functions: `main`. Important syntactic data under test: 1 match/pattern arm marker(s), 6 macro invocation(s). Feature gates in play: `rustc_attrs`.

## Control Flow
The parser/attribute pipeline intentionally receives malformed input and must recover far enough to emit the expected primary diagnostics without cascading into an ICE. Entry points/functions present: `main`.

## Dependencies
Explicit imports/extern crates: `main as _`. Compiler subsystems involved: parser, attribute validator, derive handling, lint-name parsing, and diagnostic recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/malformed`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Recovery changes can hide the intended primary error or introduce extra follow-on diagnostics.

## Test/Build Signals
Signals: 3 annotated diagnostic expectation(s). Source length is 17 line(s). Representative expected diagnostics mention: suffixed literals are not allowed in attributes; attribute value must be a literal; attribute value must be a literal.
