# Research: sources/rust/tests/ui/methods/method-ambig-two-traits-cross-crate.rs

## Purpose
This UI test documents method lookup and call diagnostics for `method-ambig-two-traits-cross-crate.rs`. The file-level comments identify the scenario as: Test an ambiguity scenario where one copy of the method is available from a trait imported from another crate.. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `me`, `main`; traits: `imported`, `Me2`. It contains 1 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure. Important syntactic data under test: 1 method-call shaped expression(s).

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `me, main`.

## Dependencies
Explicit imports/extern crates: `ambig_impl_2_lib`, `ambig_impl_2_lib::Me`. Compiletest auxiliary directives connect it to helper crates: `aux-build:ambig_impl_2_lib.rs`. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `aux-build:ambig_impl_2_lib.rs`.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: 1 annotated diagnostic expectation(s). Source length is 12 line(s). Representative expected diagnostics mention: E0034.
