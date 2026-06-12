# Research: sources/rust/compiler/rustc_middle/src/mir/syntax.rs

## Purpose

This file defines the core syntax and semantic contract of MIR operations. It intentionally contains datatype declarations and documentation rather than implementation-heavy logic, so changes to MIR's operation set, phase restrictions, and memory/control-flow semantics are reviewable in one place. It establishes the shared structures used by MIR building, borrow checking, transformations, CTFE, optimization, and code generation.

## Important APIs and Data Structures

- `MirPhase`, `AnalysisPhase`, and `RuntimePhase` define MIR dialects and phase restrictions. Their documentation records which statement, terminator, rvalue, projection, and local-info forms are allowed or disallowed in each phase.
- Borrow and pointer categories are represented by `BorrowKind`, `RawPtrKind`, `MutBorrowKind`, and `FakeBorrowKind`.
- `StatementKind<'tcx>` defines MIR statements: assignments, fake reads, discriminant writes, storage lifetime markers, place mentions, user type ascriptions, coverage statements, non-diverging intrinsics, const-eval counters, no-ops, and backward-incompatible drop hints.
- `NonDivergingIntrinsic<'tcx>`, `CopyNonOverlapping<'tcx>`, `WithRetag`, `FakeReadCause`, `CallSource`, and `InlineAsmMacro` carry statement and terminator metadata used by lowering, diagnostics, and codegen.
- `TerminatorKind<'tcx>` defines all block-ending control-flow operations: `Goto`, `SwitchInt`, unwinding exits, `Return`, `Unreachable`, `Drop`, `Call`, `TailCall`, `Assert`, `Yield`, `CoroutineDrop`, false edges/unwinds, and `InlineAsm`.
- `SwitchTargets`, `UnwindAction`, `UnwindTerminateReason`, `AssertKind<O>`, `InlineAsmOperand<'tcx>`, and `AssertMessage<'tcx>` model branch tables, unwind behavior, assertion causes, and asm operands.
- `Place<'tcx>`, `ProjectionElem<V, T>`, and `PlaceElem<'tcx>` model MIR memory locations and projection steps.
- `Operand<'tcx>`, `ConstOperand<'tcx>`, and `Rvalue<'tcx>` define value-producing MIR syntax.
- `CastKind`, `CoercionSource`, `AggregateKind<'tcx>`, `RuntimeChecks`, `UnOp`, `BinOp`, and `AssignOp` define expression-level operators and aggregate construction.

## Control Flow

The file has little executable control flow. Its effective flow is semantic: a MIR body is interpreted as statements followed by one terminator per basic block, and phase values constrain which variants may occur at each pipeline point.

The terminator declarations encode CFG shape. `Goto`, `SwitchInt`, `Drop`, `Call`, `Assert`, `Yield`, false edges, false unwinds, and inline asm may reference successor blocks; `Return`, unwind exits, `CoroutineDrop`, `TailCall`, and `Unreachable` terminate without ordinary successors. The unwind model is documented through `UnwindAction`, with cleanup blocks required to satisfy cleanup-specific graph restrictions.

Place computation is described as local plus projections. Projection semantics flow from the parent place to the child place: downcasts update variant index, fields offset into aggregate layouts, index/subslice projections perform array/slice offset calculations, opaque/unsafe-binder projections adjust type, and deref projections load pointer values before creating the pointee place.

## Dependencies

The file imports stable Rust compiler datatypes from `rustc_abi`, `rustc_ast`, `rustc_data_structures`, `rustc_hir`, `rustc_index`, `rustc_span`, `rustc_target`, and `smallvec`. It depends on MIR identifiers from `super` (`BasicBlock`, `Const`, `Local`, `UserTypeProjection`), coverage kinds from `crate::mir::coverage`, pointer coercions from `crate::ty::adjustment`, and type-system structures from `crate::ty`.

Derives from `rustc_macros` integrate these syntax types with encoding/decoding, stable hashing, type folding, and type visiting.

## Integration Points

`statement.rs` implements helpers and type computation for statements, places, operands, rvalues, projections, and operators declared here. `terminator.rs` implements successor, unwind, assertion, and edge helpers for terminator-related types declared here. `visit.rs` generates visitors over these declarations and relies on exhaustive matching to force updates when syntax changes. `traversal.rs` depends on terminator successor APIs to traverse `Body` CFGs. `mono.rs` is outside MIR syntax but intersects through monomorphized `Instance` handling used by traversal and codegen.

The broader compiler pipeline uses the phase enums as contracts: MIR building produces `Built`, borrow checking operates on analysis MIR, cleanup and drop elaboration move bodies toward runtime MIR, and CTFE/codegen consume runtime MIR.

## Risks

- This is the canonical operation set; adding a variant requires updating visitor, helper, validator, pretty-printer, and transformation logic elsewhere.
- The phase documentation is a correctness contract. If passes emit phase-disallowed variants, later validation or codegen can ICE or miscompile.
- Many semantic comments explicitly say "Needs clarification", especially around assignment, moves, calls, drops, evaluation order, memory model, and aliasing. Downstream code must be conservative where semantics are unsettled.
- `SwitchTargets` stores values and targets in parallel vectors with the invariant `targets.len() == values.len() + 1`; the representation is chosen for iterator efficiency but is easy to corrupt without helper APIs.
- Cleanup block constraints are complex and platform-sensitive, especially for MSVC landing pads.
- Size assertions at the end indicate layout sensitivity for common MIR nodes; datatype changes can affect compiler memory use.

## Test and Build Signals

No unit tests are defined here. Build signals include derives for serialization, stable hashing, type folding, and visiting, plus 64-bit `static_assert_size!` checks for `AggregateKind`, `Operand`, `Place`, `PlaceElem`, `Rvalue`, `StatementKind`, and `TerminatorKind`. Functional coverage comes from MIR validator tests, borrow-check tests, MIR optimization tests, CTFE/Miri behavior, inline asm/codegen tests, and compiler UI tests that exercise phase-specific constructs.
