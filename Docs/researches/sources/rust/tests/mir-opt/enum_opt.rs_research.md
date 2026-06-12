# Research: sources/rust/tests/mir-opt/enum_opt.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Tests that an enum with a variant with no data gets correctly transformed.

## Important APIs/Data Structures
- Defined items: enum `with`; enum `NoData`; enum `with`; enum `Candidate`; enum `which`; enum `InvalidIdxs`; enum `with`; enum `NotTrunctable`; enum `with`; enum `RandOrderDiscr`.
- Function surface: `unin`, `cand`, `invalid`, `trunc`, `rand_order`, `main`.
- Type and value anchors: `with`, `NoData`, `Candidate`, `which`, `InvalidIdxs`, `NotTrunctable`, `RandOrderDiscr`.

## Control Flow
- Entry and helper functions: `unin`, `cand`, `invalid`, `trunc`, `rand_order`, `main`.
- Notable call-like expressions or macro invocations include `Large`, `Small`, `repr`, `index`, `B`, `C`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zunsound-mir-opts
- test-mir-pass: test-mir-pass: EnumSizeOpt
- ignore: ignore-endian-big
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_BIT_WIDTH; // EMIT_MIR enum_opt.unin.EnumSizeOpt.diff; // EMIT_MIR enum_opt.cand.EnumSizeOpt.diff; // EMIT_MIR enum_opt.invalid.EnumSizeOpt.diff; // EMIT_MIR enum_opt.trunc.EnumSizeOpt.diff
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck; test-mir-pass: EnumSizeOpt; compile-flags: -Zunsound-mir-opts; ignore-endian-big.
- MIR dump expectations present (5 `EMIT_MIR` lines).
