# Research: sources/rust/tests/mir-opt/building/match/simple_match.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Test that we don't generate unnecessarily large MIR for very simple matches

## Important APIs/Data Structures
- Defined items: enum `E1`.
- Function surface: `match_bool`, `match_enum`, `main`.
- Type and value anchors: `E1`.

## Control Flow
- Entry and helper functions: `match_bool`, `match_enum`, `main`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR simple_match.match_bool.built.after.mir; // EMIT_MIR simple_match.match_enum.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (2 `EMIT_MIR` lines).
