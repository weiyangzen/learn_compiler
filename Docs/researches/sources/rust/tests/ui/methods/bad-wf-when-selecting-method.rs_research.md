# Research: sources/rust/tests/ui/methods/bad-wf-when-selecting-method.rs

## Purpose
This UI test documents method lookup and call diagnostics for `bad-wf-when-selecting-method.rs` and locks in diagnostics such as the trait bound `T: Wf` is not satisfied; the trait bound `T: Wf` is not satisfied; the method `needs_sized` exists for struct `Wrapper<T, _>`, but its trait bounds were not.... It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `needs_sized`, `test`, `main`; structs: `Wrapper`; traits: `Wf`, `Trait`, `bound`, `bounds`. Important syntactic data under test: 1 method-call shaped expression(s).

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `needs_sized, test, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: 3 annotated diagnostic expectation(s). Source length is 19 line(s). Representative expected diagnostics mention: the trait bound `T: Wf` is not satisfied; the trait bound `T: Wf` is not satisfied; the method `needs_sized` exists for struct `Wrapper<T, _>`, but its trait bounds were not satisfied.
