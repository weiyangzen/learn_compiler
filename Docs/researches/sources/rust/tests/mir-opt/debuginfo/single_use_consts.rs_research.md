# Research: sources/rust/tests/mir-opt/debuginfo/single_use_consts.rs

## Purpose
This standalone test crate is a MIR optimization test focused on debug-info-sensitive MIR behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: ! Regression test for <https://github.com/rust-lang/rust/issues/33013>.

## Important APIs/Data Structures
- Defined items: function `invalid_debuginfo`; function `foo`; function `bar`.
- Function surface: `invalid_debuginfo`, `foo`, `bar`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `invalid_debuginfo`, `foo`, `bar`.

## Dependencies
- Crate attributes include `crate_type = "lib"`.

## Integration Points
- compile-flags: compile-flags: -g -Zinline-mir -Zmir-enable-passes=+InstSimplify-after-simplifycfg,+DeadStoreElimination-final,+DestinationPropagation -Zvalidate-mir
- test-mir-pass: test-mir-pass: SingleUseConsts
- EMIT_MIR targets: // EMIT_MIR single_use_consts.invalid_debuginfo.SingleUseConsts.diff
- FileCheck-style assertions: 3 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: SingleUseConsts; compile-flags: -g -Zinline-mir -Zmir-enable-passes=+InstSimplify-after-simplifycfg,+DeadStoreElimination-final,+DestinationPropagation -Zvalidate-mir.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (3 assertion/comment lines).
