# Research: sources/rust/tests/mir-opt/gvn.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `S`; struct `Pair`; struct `FieldBorrow`; struct `MyId`; struct `TypedId`; enum `ZeroOneTwo`; enum `Never`; type alias `error`; const `N`; const `u64`; const `usize`; static `A`.
- Function surface: `subexpression_elimination`, `wrap_unwrap`, `repeated_index`, `unary`, `arithmetic`, `comparison`, `arithmetic_checked`, `arithmetic_float`, `cast`, `multiple_branches`, `references`, `dereferences`, `slices`, `duplicate_slice`, `repeat`, `pointers`, plus 30 more.
- Type and value anchors: `S`, `Pair`, `FieldBorrow`, `MyId`, `TypedId`, `ZeroOneTwo`, `Never`, `error`, `N`, `u64`, `usize`, `A`.

## Control Flow
- Entry and helper functions: `subexpression_elimination`, `wrap_unwrap`, `repeated_index`, `unary`, `arithmetic`, `comparison`, `arithmetic_checked`, `arithmetic_float`, `cast`, `multiple_branches`, `references`, `dereferences`, `slices`, `duplicate_slice`, plus 32 more.
- Notable call-like expressions or macro invocations include `feature`, `allow`, `Add`, `Mul`, `Sub`, `Div`, `Rem`, `BitAnd`, `BitOr`, `BitXor`, `Shl`, `Shr`, `u32`, `f32`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`; `std::marker::{Freeze, PhantomData}`; `std::mem::transmute`.
- Unstable features enabled: `rustc_attrs`; `custom_mir`; `core_intrinsics`; `freeze, pattern_type_range_trait, const_trait_impl, pattern_types, pattern_type_macro`.

## Integration Points
- compile-flags: compile-flags: -Zdump-mir-exclude-alloc-bytes
- test-mir-pass: test-mir-pass: GVN
- only: only-64bit
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR gvn.dereference_reborrow.GVN.diff; // EMIT_MIR gvn.field_borrow.GVN.diff; // EMIT_MIR gvn.field_borrow_2.GVN.diff; // EMIT_MIR gvn.subexpression_elimination.GVN.diff; // EMIT_MIR gvn.wrap_unwrap.GVN.diff
- FileCheck-style assertions: 487 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.
- Panic strategy or unwind behavior is part of the observable signal; build flags and target support matter.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: GVN; compile-flags: -Zdump-mir-exclude-alloc-bytes; only-64bit.
- MIR dump expectations present (42 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (487 assertion/comment lines).
