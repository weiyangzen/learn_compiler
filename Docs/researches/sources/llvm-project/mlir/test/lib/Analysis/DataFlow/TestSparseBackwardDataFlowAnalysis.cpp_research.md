# Research: sources/llvm-project/mlir/test/lib/Analysis/DataFlow/TestSparseBackwardDataFlowAnalysis.cpp

## Purpose

Implements the `test-written-to` sparse backward data-flow pass, which reports what memory resources an SSA value or values derived from it are eventually written to.

## Important APIs and Data Structures

Defines `WrittenToLatticeValue`, `WrittenTo`, `WrittenToAnalysis`, and `TestWrittenToPass`. It uses `SparseBackwardDataFlowAnalysis`, `memref::StoreOp`, call/branch operand hooks, `SymbolTableCollection`, and baseline data-flow analyses.

## Control Flow

The analysis propagates write tags backward from stores to stored values, labels branch and call operands with synthetic names, propagates dependencies from results to operands by default, and optionally treats external calls as writes to all operands. The pass prints operand/result lattices for operations tagged with `tag`.

## Dependencies

Depends on MLIR sparse data-flow framework, memref dialect, side-effect/call interfaces via baseline support, pass options, and LLVM SetVector/StringAttr utilities.

## Integration Points

Built into `MLIRTestAnalysis` for regression coverage of sparse backward analysis, interprocedural traversal, and external-call modeling.

## Risks

The lattice uses meet semantics for backward propagation and deliberately does not expect join; introducing paths that call join would abort. External call assumptions and unreachable values need conservative handling.

## Test and Build Signals

Successful build plus FileCheck tests over `test-written-to` output; options include `interprocedural` and `assume-func-writes`.
