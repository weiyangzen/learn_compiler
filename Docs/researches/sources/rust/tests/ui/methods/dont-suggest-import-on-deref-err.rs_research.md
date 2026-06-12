# Research: sources/rust/tests/ui/methods/dont-suggest-import-on-deref-err.rs

## Purpose
This UI test documents method lookup and call diagnostics for `dont-suggest-import-on-deref-err.rs`, with emphasis on autoderef-sensitive method lookup and suggestions. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`; structs: `Foo`; traits: `items`. It contains 1 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 1 method-call shaped expression(s).

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `main`.

## Dependencies
Explicit imports/extern crates: `std::clone::Clone`, `std::ops::Deref`. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: 1 annotated diagnostic expectation(s). Source length is 14 line(s). Representative expected diagnostics mention: not all trait items implemented.
