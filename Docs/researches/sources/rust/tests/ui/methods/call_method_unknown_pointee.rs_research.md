# Research: sources/rust/tests/ui/methods/call_method_unknown_pointee.rs

## Purpose
This UI test documents method lookup and call diagnostics for `call_method_unknown_pointee.rs`. The file-level comments identify the scenario as: tests that the pointee type of a raw pointer must be known to call methods on it see also: `tests/ui/editions/edition-raw-pointer-method-2018.rs`. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `a`, `b`, `c`, `d`, `main`. Important syntactic data under test: 4 method-call shaped expression(s).

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `a, b, c, d, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `edition: 2018`. Edition-specific parsing is part of the integration contract.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: edition-specific parsing, 4 annotated diagnostic expectation(s). Source length is 42 line(s). Representative expected diagnostics mention: type annotations needed; type annotations needed; type annotations needed; type annotations needed.
