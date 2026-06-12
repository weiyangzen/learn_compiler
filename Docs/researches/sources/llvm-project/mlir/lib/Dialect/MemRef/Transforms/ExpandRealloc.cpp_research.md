# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/ExpandRealloc.cpp

## Purpose
This file expands `memref.realloc` into primitive control-flow and memory operations. The transformation models realloc as an allocation/copy/deallocation path when the requested size is larger, and as a reinterpret cast of the existing buffer when it is not.

## Important APIs/data structures
The core pattern is `ExpandReallocOpPattern`, parameterized by `emitDeallocs`. It rewrites `memref::ReallocOp` using `memref::DimOp`, `memref::AllocOp`, `memref::SubViewOp`, `memref::CopyOp`, `memref::DeallocOp`, `memref::ReinterpretCastOp`, `arith::CmpIOp`, and `scf::IfOp`. Public population is through `memref::populateExpandReallocPatterns`.

## Control Flow
The pattern asserts the source and result are rank-one identity-layout memrefs. It computes the current buffer length from the static type or a `memref.dim`, computes the target length from the result type or dynamic result operand, compares them with unsigned less-than, and creates an `scf.if`. The true branch allocates the target buffer, copies the old prefix through a subview, optionally deallocates the old buffer, and yields the new allocation. The false branch reinterpret-casts the original buffer to the requested result type and yields it.

## Dependencies
The file depends on MemRef transform declarations, Arith, SCF, MemRef IR, and dialect conversion. `getValueOrCreateConstantIndexOp` is used to bridge static `OpFoldResult` values and SSA index values.

## Integration Points
`ExpandReallocPass` marks `memref.realloc` illegal and legalizes Arith, SCF, and MemRef dialects during partial conversion. The `emitDeallocs` pass option controls ownership behavior and is forwarded to pattern population. Downstream passes see explicit `alloc`, `copy`, `dealloc`, and `reinterpret_cast` operations.

## Risks
The implementation is intentionally narrow: rank-one and identity-layout constraints are asserted, not gracefully diagnosed in the pattern. If callers run it on unsupported reallocs, debug builds will assert. The true branch copies `currSize` elements and assumes the new buffer is larger because of the guard. The deallocation option changes ownership semantics and must match the surrounding buffer lifetime strategy.

## Test/build signals
Tests should check dynamic and static source/result sizes, both branches of the emitted `scf.if`, and `emitDeallocs` behavior. Build signals include MemRef transform pass generation plus linkage against Arith, SCF, and MemRef dialect libraries.
