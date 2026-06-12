# Research: sources/llvm-project/mlir/include/mlir/TableGen/Successor.h

## Purpose
Provides TableGen wrappers for successor constraints and named successors used by branch-like operations.

## Important APIs/Data Structures
`Successor` derives from `Constraint`, recognizes `CK_Successor`, and exposes `isVariadic()`. `NamedSuccessor` pairs a successor name with its constraint and forwards variadic checks.

## Control Flow
ODS consumers wrap successor entries, query cardinality, and generate successor accessors, parser/printer logic, and verifier checks for terminator-like operations.

## Dependencies
Depends on MLIR support and `Constraint.h`. It shares the same constraint kind mechanism as operands, types, regions, and properties.

## Integration Points
Integrated into op generation for operations with CFG successors and branch operands, including generated APIs used by control-flow passes.

## Risks
Wrong variadic modeling changes successor indexing and can break generated control-flow interfaces. Errors may appear as malformed parsing or verifier failures for branch operations.

## Test/Build Signals
Signals include op TableGen generation, CFG successor accessor compilation, parser/verifier tests for branch-like ops, and analyses that traverse successors.
