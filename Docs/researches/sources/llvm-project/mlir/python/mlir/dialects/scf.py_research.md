# Research: sources/llvm-project/mlir/python/mlir/dialects/scf.py

## Purpose
Adds ergonomic constructors and region helpers for SCF loops, forall, if, in_parallel, and index_switch.

## Important APIs/Data Structures
Replacement `ForOp`, `ForallOp`, `InParallelOp`, `IfOp`, `IndexSwitchOp`; helpers `_dispatch_index_op_fold_results`, `for_`, `index_switch`.

## Control Flow
Normalizes iter/shared args and mixed static/dynamic bounds, infers result/block argument types, appends regions, and uses insertion points for generator-style loop body construction.

## Dependencies
Generated SCF ops, `arith.constant`, MLIR IR classes, ODS result/value helpers, and typing utilities.

## Integration Points
High-level Python API for structured control-flow IR and region construction.

## Risks
`ForallOp` uses `assert` for bound length checks; `for_` must be consumed correctly; eager block appends assume fresh ops.

## Test/Build Signals
Build for loops with/without iter args, forall with static/dynamic bounds, if with else, in_parallel terminators, and index switches.
