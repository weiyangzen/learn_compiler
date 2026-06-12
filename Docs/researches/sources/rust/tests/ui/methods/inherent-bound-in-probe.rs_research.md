# Research: sources/rust/tests/ui/methods/inherent-bound-in-probe.rs

## Purpose
This UI test documents method lookup and call diagnostics for `inherent-bound-in-probe.rs`. The file-level comments identify the scenario as: Fixes #110131 The issue is that we were constructing an `ImplDerived` cause code for the `&'a T: IntoIterator<Item = &'a u8>` obligation for `Helper::new`, which is. It belongs to the `methods` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `new`, `into_iter`, `main`; structs: `SeqBuffer`, `Helper`, `BitReaderWrapper`. It contains 2 `impl` block(s), so trait or inherent implementation selection is part of the exercised structure.

## Control Flow
Receivers and call expressions trigger method probing, autoderef/autoref, candidate filtering, argument-count checks, and final diagnostics or successful resolution. Entry points/functions present: `new, into_iter, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: method probe, autoderef/autoref, trait candidate selection, UFCS, and argument checking.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/methods`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `compile-flags: -Zwrite-long-types-to-disk=yes`.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Method probe ranking and suggestion heuristics can change which candidate is reported and whether the expected help text appears.

## Test/Build Signals
Signals: custom compile flags, 2 annotated diagnostic expectation(s). Source length is 49 line(s). Representative expected diagnostics mention: `Helper<'a, T>` is not an iterator; overflow evaluating the requirement `&_: IntoIterator`.
