# Research: sources/llvm-project/mlir/test/lib/Analysis/TestCFGLoopInfo.cpp

## Purpose

Implements `test-cfg-loop-info`, a pass that prints MLIR CFG loop information for function-like operations.

## Important APIs and Data Structures

Uses `CFGLoopInfo`, `DominanceInfo`, `FunctionOpInterface`, and `InterfacePass`. The pass prints block operands and top-level/nested loop information.

## Control Flow

For a function body, it prints the test label and block identifiers, handles empty/single-block/no-loop cases, builds a dominator tree, constructs `CFGLoopInfo`, and prints loops if present.

## Dependencies

Depends on MLIR CFG loop analysis, dominance analysis, function interfaces, and pass infrastructure.

## Integration Points

Built into `MLIRTestAnalysis`; used by regression tests for CFG loop discovery and formatting.

## Risks

Loop detection depends on dominance and valid CFG shape. Output block numbering is deliberately printed first so tests can bind names; changing format can break checks.

## Test and Build Signals

Builds in the test library; runtime signal is stderr output from `test-cfg-loop-info`.
