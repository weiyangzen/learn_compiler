# Research: sources/rust/tests/ui/methods/method-argument-inference-associated-type.rs

## Purpose
This UI test documents method lookup and call diagnostics for `method-argument-inference-associated-type.rs` and preserves the compiler behavior exercised by the contained Rust program. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `call`, `main`; structs: `ClientMap`, `ClientMap2`, `S`; traits: `Service`. It contains 2 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 3 method-call shaped expression(s).

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `call, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `run-pass`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: run-pass success. Source length is 29 line(s).
