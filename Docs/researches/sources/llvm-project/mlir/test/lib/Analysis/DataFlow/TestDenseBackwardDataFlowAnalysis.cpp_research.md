# Research: sources/llvm-project/mlir/test/lib/Analysis/DataFlow/TestDenseBackwardDataFlowAnalysis.cpp

## Purpose

Implements the `test-next-access` pass, a dense backward data-flow analysis that annotates tagged operations with the next memory access for each operand.

## Important APIs and Data Structures

Important types are `NextAccess`, `NextAccessAnalysis`, and `TestNextAccessPass`. It uses `DenseBackwardDataFlowAnalysis`, call and region branch transfer hooks, `MemoryEffectOpInterface`, `DataFlowSolver`, `SymbolTableCollection`, and shared `UnderlyingValueAnalysis`/`AccessLatticeBase` utilities.

## Control Flow

The backward analysis starts from exit state, walks operations in reverse, resolves memory effects to underlying values, meets successor state, and records the current op as the next access. The pass loads baseline analyses, runs the solver, and writes `next_access` plus region-entry `next_at_entry_point` attributes on operations with a `name` tag.

## Dependencies

Depends on MLIR data-flow framework, dense analysis utilities, call/control-flow interfaces, side-effect interfaces, test dialect ops, symbol tables, and debug logging.

## Integration Points

Part of `MLIRTestAnalysis`; used by tests that verify backward dense data-flow behavior across regions, calls, external callees, and memory-effect-free anchor unioning.

## Risks

Backward analyses are sensitive to unknown exit state, external call assumptions, and special region/call transfer timing. Incorrect anchor unioning across memory effects or premature propagation before underlying values converge can produce unsound next-access attributes.

## Test and Build Signals

Build signal is `MLIRTestAnalysis`; runtime signal is FileCheck over MLIR after running `test-next-access`, including optional `interprocedural` and `assume-func-reads` behavior.
