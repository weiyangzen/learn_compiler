# Research: sources/llvm-project/mlir/include/mlir/Reducer/Passes.td

## Purpose
This TableGen file declares the MLIR reducer passes and their command-line options.

## Important APIs/Data Structures
`CommonReductionPassOptions` defines shared tester options: `testerName` as `--test` and `testerArgs` as repeated `--test-arg`. `ReductionTreePass` has command name `reduction-tree` and `traversalModeId` option `--traversal-mode`. `OptReductionPass` has command name `opt-reduction-pass` plus `--opt-pass` and `--opt-pass-file`.

## Control Flow
MLIR TableGen consumes these definitions to generate pass declaration, option storage, parsing, and registration code. Reducer tools then parse the options, construct tester state, and run either tree-based reduction or optimization-pass-based reduction.

## Dependencies
It includes `mlir/Pass/PassBase.td` and is consumed by `Reducer/CMakeLists.txt` with `-gen-pass-decls -name Reducer`.

## Integration Points
Generated declarations are included by `Passes.h`. The options connect reducer passes to `Tester`, traversal mode selection in `ReductionNode`, and pass-pipeline based reduction.

## Risks
Option defaults are string literals in TableGen and must match implementation assumptions. The unsigned traversal mode id must stay aligned with the `TraversalMode` enum. `optPass` and `optPassFile` conflict or precedence rules must be enforced by pass implementation.

## Test/Build Signals
Build should generate `Passes.h.inc` and pass docs. Runtime tests should parse each option, select traversal modes, pass tester arguments to `Tester`, and reject invalid or incomplete optimization pass inputs.
