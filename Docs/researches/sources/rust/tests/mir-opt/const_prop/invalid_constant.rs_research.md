# Research: sources/rust/tests/mir-opt/const_prop/invalid_constant.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Verify that we can pretty print invalid constants.

## Important APIs/Data Structures
- Defined items: struct `Str`; enum `E`; enum `Empty`; enum `with`; enum `without`; union `InvalidChar`; union `InvalidTag`; union `NoVariants`; const `S`.
- Function surface: `main`.
- Type and value anchors: `Str`, `E`, `Empty`, `with`, `without`, `InvalidChar`, `InvalidTag`, `NoVariants`, `S`.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `feature`, `allow`, `derive`, `repr`.

## Dependencies
- Unstable features enabled: `adt_const_params, unsized_const_params`.

## Integration Points
- compile-flags: compile-flags: -Zmir-enable-passes=+RemoveZsts -Zdump-mir-exclude-alloc-bytes
- test-mir-pass: test-mir-pass: GVN
- EMIT_MIR targets: // EMIT_MIR invalid_constant.main.RemoveZsts.diff; // EMIT_MIR invalid_constant.main.GVN.diff
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.

## Test/Build Signals
- Compiletest directives present: skip-filecheck; test-mir-pass: GVN; compile-flags: -Zmir-enable-passes=+RemoveZsts -Zdump-mir-exclude-alloc-bytes.
- MIR dump expectations present (2 `EMIT_MIR` lines).
