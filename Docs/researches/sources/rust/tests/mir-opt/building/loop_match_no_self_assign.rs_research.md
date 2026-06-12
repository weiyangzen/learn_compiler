# Research: sources/rust/tests/mir-opt/building/loop_match_no_self_assign.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Regression test for <https://github.com/rust-lang/rust/issues/143806> This used to avoid building invalid MIR with a self-assignment like `_1 = copy _1`.

## Important APIs/Data Structures
- Defined items: function `helper`.
- Function surface: `helper`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `helper`.
- Notable call-like expressions or macro invocations include `allow`, `feature`.

## Dependencies
- Unstable features enabled: `loop_match`.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR loop_match_no_self_assign.helper.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (1 `EMIT_MIR` lines).
