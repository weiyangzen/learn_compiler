# Research: sources/rust/tests/mir-opt/const_debuginfo.rs

## Purpose
This standalone test crate is a MIR optimization test focused on debug-info-sensitive MIR behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `Point`; const `Option`.
- Function surface: `main`.
- Type and value anchors: `Point`, `Option`.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `allow`.

## Dependencies
- Crate attributes include `allow(unused)`.

## Integration Points
- compile-flags: compile-flags: -C overflow-checks=no -Zmir-enable-passes=+GVN -Zdump-mir-exclude-alloc-bytes
- test-mir-pass: test-mir-pass: SingleUseConsts
- EMIT_MIR targets: // EMIT_MIR const_debuginfo.main.SingleUseConsts.diff
- FileCheck-style assertions: 10 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: SingleUseConsts; compile-flags: -C overflow-checks=no -Zmir-enable-passes=+GVN -Zdump-mir-exclude-alloc-bytes.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (10 assertion/comment lines).
