# Research: sources/rust/tests/mir-opt/building/match/never_patterns.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: enum `Void`.
- Function surface: `opt1`, `opt2`, `opt3`, `main`.
- Type and value anchors: `Void`.

## Control Flow
- Entry and helper functions: `opt1`, `opt2`, `opt3`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `allow`, `assert_eq`.

## Dependencies
- Unstable features enabled: `never_patterns`.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR never_patterns.opt1.SimplifyCfg-initial.after.mir; // EMIT_MIR never_patterns.opt2.SimplifyCfg-initial.after.mir; // EMIT_MIR never_patterns.opt3.SimplifyCfg-initial.after.mir
- FileCheck-style assertions: 12 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- MIR dump expectations present (3 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (12 assertion/comment lines).
