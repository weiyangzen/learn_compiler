# Research: sources/rust/tests/ui/methods/fulfillment-disqualifies-method.rs

## Purpose
This UI test documents method lookup and call diagnostics for `fulfillment-disqualifies-method.rs`. The file-level comments identify the scenario as: Tests that using fulfillment in the trait solver means that we detect that a method is impossible, leading to no ambiguity.. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `method`, `main`; structs: `W`; traits: `solver`, `Constrain`, `Impossible`. It contains 3 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 1 method-call shaped expression(s).

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `method, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `check-pass`; `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: check-pass success, custom compile flags. Source length is 33 line(s).
