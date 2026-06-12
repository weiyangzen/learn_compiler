# Research: sources/rust/tests/ui/methods/disambiguate-multiple-trait-2.rs

## Purpose
This UI test documents method lookup and call diagnostics for `disambiguate-multiple-trait-2.rs`, with emphasis on ambiguous method-candidate diagnostics. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `foo`, `a`, `main`; structs: `S`; traits: `A`, `B`, `C`. It contains 2 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 1 method-call shaped expression(s).

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `foo, a, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: 29 annotated diagnostic expectation(s). Source length is 55 line(s). Representative expected diagnostics mention: ambiguous `Type` from `A`; candidate #1; candidate #1; ambiguous `Type` from `B`.
