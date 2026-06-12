# Research: sources/rust/compiler/rustc_public/src/mir/body.rs

## Purpose
This module defines the stable MIR body representation: control-flow graph blocks, locals, statements, terminators, operands, places, rvalues, projections, debug info, borrow/cast metadata, and helper methods for type derivation.

## Important APIs/data structures
Key structures include `Body`, `LocalDecl`, `BasicBlock`, `Terminator`, `InlineAsmOperand`, `Statement`, `Place`, `ConstOperand`, `VarDebugInfo`, `SourceInfo`, `SwitchTargets`, and many enums: `TerminatorKind`, `UnwindAction`, `AssertMessage`, `BinOp`, `UnOp`, `StatementKind`, `Rvalue`, `AggregateKind`, `Operand`, `ProjectionElem`, `BorrowKind`, `RawPtrKind`, `Mutability`, `PointerCoercion`, and `CastKind`. `RETURN_LOCAL` identifies local zero.

## Control flow
`Body::new` validates that locals include return and argument locals. Accessors split locals into return, argument, and inner locals. `TerminatorKind::successors` computes CFG edges, including unwind cleanup targets. `AssertMessage::description` maps assertion variants to diagnostic text. `Rvalue::ty`, `Operand::ty`, `Place::ty`, and `ProjectionElem::ty` derive result types from locals and projection chains, delegating some operations to compiler-interface type constructors.

## Dependencies
The module depends on public type APIs, compiler-interface `with`, MIR pretty printing, public `Error`, `Opaque`, `Span`, and `Symbol`. Many derived `Serialize` implementations support external tooling.

## Integration points
`CompilerInterface::mir_body` and `Instance::body` return `Body`. Visitors traverse these structures, and pretty printing emits them. Analysis tools primarily consume this module's data structures.

## Risks
Type derivation assumes the provided locals slice belongs to the same body; wrong locals can cause bad results or indexing panics. `ProjectionElem::subslice_ty` performs arithmetic that can underflow for malformed projections. MIR semantics are documented but still evolving, especially coroutine, reborrow, runtime check, and inline asm details.

## Test/build signals
Tests should cover `Body::new` invariants, local partitioning, successor lists for all terminators, unwind behavior, assert descriptions, operand/rvalue/place type derivation, projection typing errors, and pretty-print round trips for representative MIR.
