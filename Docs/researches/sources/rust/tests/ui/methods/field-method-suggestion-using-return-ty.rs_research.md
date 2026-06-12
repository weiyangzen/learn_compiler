# Research: sources/rust/tests/ui/methods/field-method-suggestion-using-return-ty.rs

## Purpose
This UI test documents method lookup and call diagnostics for `field-method-suggestion-using-return-ty.rs` and locks in diagnostics such as no method named `as_mut` found for reference `&Wrapper<Option<i32>>` in the current scope; one of the expressions' fields has a method of the same name; items from traits can.... It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `inner_mut`, `inner_mut_bad`, `main`; structs: `Wrapper`. It contains 1 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 2 method-call shaped expression(s).

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `inner_mut, inner_mut_bad, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: 5 annotated diagnostic expectation(s). Source length is 19 line(s). Representative expected diagnostics mention: no method named `as_mut` found for reference `&Wrapper<Option<i32>>` in the current scope; one of the expressions' fields has a method of the same name; items from traits can only be used if; no method named `as_mut`....
