# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPOpsInterfaces.td

## Purpose
Defines OpenMP dialect operation interfaces used to share behavior across clause-bearing operations, outlineable regions, loop wrappers, composite constructs, declare-target-capable operations, and offload modules.

## Important APIs/Data Structures
`BlockArgOpenMPClause` generates per-clause operand, count, start-index, and block-argument accessors. `BlockArgOpenMPOpInterface` validates and exposes clause-defined entry block arguments. `OutlineableOpenMPOpInterface` provides `getAllocaBlock`. `MapClauseOwningOpInterface` exposes map operands. `LoopWrapperInterface` resolves nested wrappers and wrapped loops. `ComposableOpInterface` handles the discardable `omp.composite` marker. `DeclareTargetInterface` and `OffloadModuleInterface` manage OpenMP offload attributes.

## Control Flow
Interface methods are inline C++ snippets emitted into generated classes. Clause block arguments are ordered cumulatively by a fixed clause list. Loop-wrapper methods walk the immediate nested op until the wrapped loop is reached. Interface verifiers enforce minimum region arguments and wrapper structure through generated verification hooks.

## Dependencies
Uses MLIR `OpBase.td` and references OpenMP types and attributes generated elsewhere, including `DeclareTargetAttr` and `FlagsAttr`.

## Integration Points
Operations in `OpenMPOps.td` opt into these interfaces to support generic transformations, outlining, privatization, target mapping, composite construct handling, and offload metadata management.

## Risks
The clause ordering in this file is a contract with operation assembly formats and region arguments. Any mismatch can corrupt operand-to-block-argument pairing. Attribute names such as `omp.declare_target`, `omp.is_target_device`, and `omp.flags` are string contracts used across passes.

## Test/Build Signals
Generated interface declarations/definitions must compile. Verifier tests for region argument counts, loop-wrapper nesting, map operand access, declare-target attributes, and offload module attributes are the meaningful signals.
