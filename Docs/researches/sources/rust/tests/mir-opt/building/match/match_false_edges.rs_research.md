# Research: sources/rust/tests/mir-opt/building/match/match_false_edges.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: no_mangle to make sure this gets instantiated even in an executable.

## Important APIs/Data Structures
- Defined items: function `guard`; function `guard2`; function `full_tested_match`; function `full_tested_match2`; function `main`.
- Function surface: `guard`, `guard2`, `full_tested_match`, `full_tested_match2`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `guard`, `guard2`, `full_tested_match`, `full_tested_match2`, `main`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR match_false_edges.full_tested_match.built.after.mir; // EMIT_MIR match_false_edges.full_tested_match2.built.after.mir; // EMIT_MIR match_false_edges.main.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (3 `EMIT_MIR` lines).
