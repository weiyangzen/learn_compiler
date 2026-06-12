# Research: sources/rust/tests/ui/methods/auxiliary/method_self_arg2.rs

## Purpose
This UI test documents method lookup and call diagnostics for `method_self_arg2.rs`. The file-level comments identify the scenario as: Test internal call.. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `get_count`, `run_trait`, `foo1`, `foo2`, `foo3`, `bar1`, `bar2`, `bar3`; structs: `Foo`; traits: `Bar`. It contains 2 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure.

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `get_count, run_trait, foo1, foo2, foo3, bar1`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior. Because this is an auxiliary crate, its integration point is another UI test that compiles it as support input rather than a standalone diagnostic check.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: default UI compiletest expectations. Source length is 53 line(s).
