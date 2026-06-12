# Research: sources/rust/tests/ui/methods/call_method_unknown_referent2.rs

## Purpose
This UI test documents method lookup and call diagnostics for `call_method_unknown_referent2.rs`. The file-level comments identify the scenario as: tests that the referent type of a reference must be known to call methods on it Ensure calls to outer methods work even if inner methods can't be resolved due to the type variable. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `foo`, `main`; structs: `SmartPtr`. It contains 2 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 1 macro invocation(s), 1 method-call shaped expression(s). Feature gates in play: `arbitrary_self_types`.

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `foo, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `edition: 2018`; `run-pass`. Edition-specific parsing is part of the integration contract.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: run-pass success, edition-specific parsing. Source length is 25 line(s).
