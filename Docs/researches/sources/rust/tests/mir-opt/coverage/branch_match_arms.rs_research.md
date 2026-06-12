# Research: sources/rust/tests/mir-opt/coverage/branch_match_arms.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR coverage instrumentation. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: enum `Enum`.
- Function surface: `main`, `consume`.
- Type and value anchors: `Enum`.

## Control Flow
- Entry and helper functions: `main`, `consume`.
- Notable call-like expressions or macro invocations include `feature`, `A`, `B`, `C`, `D`, `inline`, `coverage`, `black_box`.

## Dependencies
- Unstable features enabled: `coverage_attribute`.

## Integration Points
- compile-flags: compile-flags: -Cinstrument-coverage -Zno-profiler-runtime -Zcoverage-options=branch
- test-mir-pass: test-mir-pass: InstrumentCoverage
- EMIT_MIR targets: // EMIT_MIR branch_match_arms.main.InstrumentCoverage.diff
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: InstrumentCoverage; compile-flags: -Cinstrument-coverage -Zno-profiler-runtime -Zcoverage-options=branch; skip-filecheck.
- MIR dump expectations present (1 `EMIT_MIR` lines).
