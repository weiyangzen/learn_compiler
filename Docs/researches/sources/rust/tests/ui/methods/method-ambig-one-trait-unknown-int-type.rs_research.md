# Research: sources/rust/tests/ui/methods/method-ambig-one-trait-unknown-int-type.rs

## Purpose
This UI test documents method lookup and call diagnostics for `method-ambig-one-trait-unknown-int-type.rs`. The file-level comments identify the scenario as: Test that we invoking `foo()` successfully resolves to the trait `Foo` (prompting the mismatched types error) but does not influence the choice of what kind of `Vec` we have, eventually leading to a type error.. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `foo`, `m1`, `m2`, `main`; traits: `Foo`, `and`. It contains 2 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 2 method-call shaped expression(s).

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `foo, m1, m2, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: 3 annotated diagnostic expectation(s). Source length is 37 line(s). Representative expected diagnostics mention: type annotations needed; type annotations needed; mismatched types.
