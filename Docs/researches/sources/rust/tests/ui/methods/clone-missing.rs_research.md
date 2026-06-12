# Research: sources/rust/tests/ui/methods/clone-missing.rs

## Purpose
This UI test documents method lookup and call diagnostics for `clone-missing.rs`. The file-level comments identify the scenario as: ! This test checks that calling `.clone()` on a type that does ! not implement the `Clone` trait results in a compilation error. ! The `NotClone` and AlsoNotClone structs do not derive or. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `not_clone`, `also_not_clone`, `main`; structs: `NotClone`, `AlsoNotClone`; traits: `results`. Important syntactic data under test: 3 method-call shaped expression(s).

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `not_clone, also_not_clone, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: 2 annotated diagnostic expectation(s). Source length is 35 line(s). Representative expected diagnostics mention: no method named `clone` found; no method named `clone` found.
