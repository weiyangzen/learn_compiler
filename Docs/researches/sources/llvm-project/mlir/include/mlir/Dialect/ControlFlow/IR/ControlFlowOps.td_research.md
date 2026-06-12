# Research: sources/llvm-project/mlir/include/mlir/Dialect/ControlFlow/IR/ControlFlowOps.td

## Purpose
Defines MLIR's low-level `cf` dialect and its block-based control-flow operations.

## Important APIs/Data Structures
Definitions include `ControlFlow_Dialect`, `CF_Op`, `AssertOp`, `BranchOp`, `CondBranchOp`, and `SwitchOp`. Important interfaces and traits include `BranchOpInterface`, `WeightedBranchOpInterface`, `MemoryEffectsOpInterface`, `Pure`, `Terminator`, `AttrSizedOperandSegments`, and custom switch assembly parsing.

## Control Flow
TableGen emits op classes, operand/successor accessors, builders, canonicalizer hooks, verifiers, and assembly formats. At runtime, branch ops terminate blocks and route operands to successor block arguments according to their generated accessors and interface methods.

## Dependencies
Depends on enum attributes, op assembly interfaces, control-flow interfaces, side-effect interfaces, and Arith as a dependent dialect for the `cf` dialect.

## Integration Points
Integrated by `ControlFlowOps.h`, CFG transformations, conversion patterns, bytecode, and analyses that use MLIR branch interfaces.

## Risks
Successor operand segment bookkeeping is error-prone. Rewriting branches must keep operand counts/types aligned with destination block arguments, and `cf.switch` must keep case values, segments, operands, and successors consistent.

## Test/Build Signals
Build signals are generated ControlFlow op declarations/definitions. Tests should cover parsing, printing, verifier failures, canonicalization, branch weight handling, and region/CFG transformations.
