# Research: sources/llvm-project/mlir/unittests/Dialect/OpenACC/OpenACCUtilsTilingTest.cpp

## Purpose
This file tests OpenACC loop tiling and uncollapse utilities.

## Important APIs/Data Structures
Key APIs are `tileACCLoops` and `uncollapseLoops`. Tests use `acc::LoopOp`, loop lower/upper/step operands, `LoopParMode::loop_independent`, collapse attributes, nested loop collection helpers, `IRRewriter`, and tile-size values.

## Control Flow
The fixture loads OpenACC, Arith, MemRef, and Func dialects. Tiling tests create module/function containers, build one or more `acc.loop` operations, call `tileACCLoops`, and verify the resulting outer tile loop contains expected nested element loops and induction variables. Uncollapse tests build collapsed loops with multiple induction variables and split them into nested loop structures based on tile and collapse counts, checking outer/inner argument and bound counts.

## Dependencies
The file depends on `OpenACCUtilsTiling.h`, OpenACC IR, Arith constants, Func module scaffolding, MemRef availability, builtin ops/types, and GoogleTest.

## Integration Points
These utilities support OpenACC loop transformation pipelines that need tiled loop nests or reconstruction of collapsed iteration spaces.

## Risks
Tiling can misplace induction variables or lose bounds. Uncollapse must preserve nesting and split collapse groups consistently with attributes.

## Test/Build Signals
Passing tests show representative single-loop, nested-loop, two-level, and three-level transformations produce expected OpenACC loop structures.
