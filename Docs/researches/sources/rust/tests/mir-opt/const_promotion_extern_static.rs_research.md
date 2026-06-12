# Research: sources/rust/tests/mir-opt/const_promotion_extern_static.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: static `X`; static `Y`; static `BAR`; static `FOO`; static `BOP`.
- Function surface: `main`.
- Type and value anchors: `X`, `Y`, `BAR`, `FOO`, `BOP`.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `as_ptr`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- ignore: ignore-endian-big
- EMIT_MIR targets: // EMIT_MIR const_promotion_extern_static.BAR.PromoteTemps.diff; // EMIT_MIR const_promotion_extern_static.BAR-promoted[0].SimplifyCfg-pre-optimizations.after.mir; // EMIT_MIR const_promotion_extern_static.FOO.PromoteTemps.diff; // EMIT_MIR const_promotion_extern_static.FOO-promoted[0].SimplifyCfg-pre-optimizations.after.mir; // EMIT_MIR const_promotion_extern_static.BOP.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.

## Test/Build Signals
- Compiletest directives present: skip-filecheck; ignore-endian-big.
- MIR dump expectations present (5 `EMIT_MIR` lines).
