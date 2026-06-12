# Research: sources/rust/tests/ui/methods/call_method_unknown_referent.rs

## Purpose
This UI test documents method lookup and call diagnostics for `call_method_unknown_referent.rs`. The file-level comments identify the scenario as: tests that the referent type of a reference must be known to call methods on it Same again, but with a smart pointer type Same again, but with a smart pointer type. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `foo`, `a`, `b`, `c`, `main`; structs: `SmartPtr`. It contains 2 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 4 method-call shaped expression(s). Feature gates in play: `arbitrary_self_types`.

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `foo, a, b, c, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `edition: 2018`. Edition-specific parsing is part of the integration contract.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: edition-specific parsing, 3 annotated diagnostic expectation(s). Source length is 53 line(s). Representative expected diagnostics mention: type annotations needed; type annotations needed; no method named `read` found for struct `SmartPtr<T>`.
