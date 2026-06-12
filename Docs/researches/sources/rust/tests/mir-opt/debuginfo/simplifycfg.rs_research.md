# Research: sources/rust/tests/mir-opt/debuginfo/simplifycfg.rs

## Purpose
This standalone test crate is a MIR optimization test focused on debug-info-sensitive MIR behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `Foo`.
- Function surface: `drop_debuginfo`, `preserve_debuginfo_1`, `preserve_debuginfo_2`, `preserve_debuginfo_3`, `preserve_debuginfo_identical_succs`.
- Type and value anchors: `Foo`.

## Control Flow
- Entry and helper functions: `drop_debuginfo`, `preserve_debuginfo_1`, `preserve_debuginfo_2`, `preserve_debuginfo_3`, `preserve_debuginfo_identical_succs`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `copy`, `Goto`, `Return`, `switchInt`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`.
- Unstable features enabled: `core_intrinsics, custom_mir`.

## Integration Points
- compile-flags: compile-flags: -Zmir-enable-passes=+DeadStoreElimination-initial
- test-mir-pass: test-mir-pass: SimplifyCfg-final
- EMIT_MIR targets: // EMIT_MIR simplifycfg.drop_debuginfo.SimplifyCfg-final.diff; // EMIT_MIR simplifycfg.preserve_debuginfo_1.SimplifyCfg-final.diff; // EMIT_MIR simplifycfg.preserve_debuginfo_2.SimplifyCfg-final.diff; // EMIT_MIR simplifycfg.preserve_debuginfo_3.SimplifyCfg-final.diff; // EMIT_MIR simplifycfg.preserve_debuginfo_identical_succs.SimplifyCfg-final.diff
- FileCheck-style assertions: 52 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: SimplifyCfg-final; compile-flags: -Zmir-enable-passes=+DeadStoreElimination-initial.
- MIR dump expectations present (5 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (52 assertion/comment lines).
