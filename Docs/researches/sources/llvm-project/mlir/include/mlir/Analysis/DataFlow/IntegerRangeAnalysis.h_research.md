# Research: sources/llvm-project/mlir/include/mlir/Analysis/DataFlow/IntegerRangeAnalysis.h

## Purpose
This header declares sparse forward integer range analysis and helper queries for proving non-negativity or replacing values with constants. It supports transformations over arithmetic and custom dialect operations that implement range inference.

## Important APIs/Data Structures
`IntegerValueRangeLattice` derives from `Lattice<IntegerValueRange>` and overrides `join(const AbstractSparseLattice &)` to apply widening after enough merge-site changes. `IntegerRangeAnalysis` derives from `SparseForwardDataFlowAnalysis<IntegerValueRangeLattice>` and overrides `setToEntryState`, `visitOperation`, and `visitNonControlFlowArguments`. Helper functions include `staticallyNonNegative(DataFlowSolver &, Operation *)`, `staticallyNonNegative(DataFlowSolver &, Value)`, and `maybeReplaceWithConstant`.

## Control Flow
Entry states are set to the maximum range for the lattice anchor. Operation visits dispatch to `InferIntRangeInterface`. Non-control-flow arguments use interface-provided facts or loop induction-variable reasoning. Merge-site joins may widen to guarantee convergence on loop-carried values that otherwise ratchet one step at a time.

## Dependencies
It depends on `SparseAnalysis.h` and `InferIntRangeInterface.h`, and forward declares `RewriterBase`. Like divisibility analysis, it depends on `DeadCodeAnalysis` in the solver context and silently no-ops if absent.

## Integration Points
The analysis feeds arithmetic simplifications such as signed-to-unsigned rewrites, branch elimination, and constant replacement. Custom dialects can participate by implementing `InferIntRangeInterface`.

## Risks
The header guard spelling is `INTEGERANGEANALYSIS`, which is unusual but internally consistent. Widening trades precision for convergence; tests must ensure realistic bounded cases still remain precise enough. Helper queries may be inaccurate for `index` if a non-64-bit index width is relevant.

## Test/Build Signals
Tests should cover transfer through `InferIntRangeInterface`, loop-carried widening convergence, non-negative operation/value queries, constant replacement, and behavior when `DeadCodeAnalysis` is missing from the solver.
