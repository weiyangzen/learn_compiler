# Research: sources/rust/tests/mir-opt/building/match/sort_candidates.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Check specific cases of sorting candidates in match lowering.

## Important APIs/Data Structures
- Defined items: function `constant_eq`; function `disjoint_ranges`; function `main`.
- Function surface: `constant_eq`, `disjoint_ranges`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `constant_eq`, `disjoint_ranges`, `main`.
- Notable call-like expressions or macro invocations include `contains`, `switchInt`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR sort_candidates.constant_eq.SimplifyCfg-initial.after.mir; // EMIT_MIR sort_candidates.disjoint_ranges.SimplifyCfg-initial.after.mir
- FileCheck-style assertions: 11 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (11 assertion/comment lines).
