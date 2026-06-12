# Research: sources/rust/tests/mir-opt/coverage/instrument_coverage.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR coverage instrumentation. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Test that `-C instrument-coverage` injects Coverage statements. The Coverage::CounterIncrement statements are later converted into LLVM instrprof.increment intrinsics, during codegen.

## Important APIs/Data Structures
- Defined items: function `main`; function `bar`.
- Function surface: `main`, `bar`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`, `bar`.
- Notable call-like expressions or macro invocations include `inline`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Cinstrument-coverage -Zno-profiler-runtime
- test-mir-pass: test-mir-pass: InstrumentCoverage
- EMIT_MIR targets: // EMIT_MIR instrument_coverage.main.InstrumentCoverage.diff; // EMIT_MIR instrument_coverage.bar.InstrumentCoverage.diff
- FileCheck-style assertions: 8 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: InstrumentCoverage; compile-flags: -Cinstrument-coverage -Zno-profiler-runtime.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (8 assertion/comment lines).
