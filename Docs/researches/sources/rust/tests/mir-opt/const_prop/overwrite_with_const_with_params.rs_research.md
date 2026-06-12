# Research: sources/rust/tests/mir-opt/const_prop/overwrite_with_const_with_params.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Regression test for https://github.com/rust-lang/rust/issues/118328

## Important APIs/Data Structures
- Defined items: struct `SizeOfConst`; const `SIZE`; const `SizeOfConst`; `impl SizeOfConst<T>`.
- Function surface: `size_of`, `main`.
- Type and value anchors: `SizeOfConst`, `SIZE`.

## Control Flow
- Entry and helper functions: `size_of`, `main`.
- Notable call-like expressions or macro invocations include `allow`, `assert_eq`.

## Dependencies
- Crate attributes include `allow(unused_assignments)`.

## Integration Points
- compile-flags: compile-flags: -O
- test-mir-pass: test-mir-pass: GVN
- EMIT_MIR targets: // EMIT_MIR overwrite_with_const_with_params.size_of.GVN.diff
- FileCheck-style assertions: 4 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: GVN; compile-flags: -O.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (4 assertion/comment lines).
