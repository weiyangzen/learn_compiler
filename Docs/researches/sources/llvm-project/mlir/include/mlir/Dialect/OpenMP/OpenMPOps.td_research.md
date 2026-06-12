# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPOps.td

## Purpose
Defines the OpenMP dialect operation surface in TableGen, covering data-sharing recipes, structured directives, canonical-loop transform operations, target/data mapping operations, synchronization, atomics, reductions, allocation helpers, and OpenMP 5.x/6.0 constructs.

## Important APIs/Data Structures
Key operation definitions include `PrivateClauseOp`, `ParallelOp`, `TeamsOp`, `SectionsOp`, `SingleOp`, `ScopeOp`, `CanonicalLoopOp`, loop wrappers, `MapInfoOp`, target-data/update/enter/exit/target ops, atomics, `DeclareMapperOp`, `DeclareReductionOp`, allocation/free ops, and helper ops such as `AffinityEntryOp`, `IteratorOp`, and `GroupprivateOp`. The file relies heavily on generated operand structs from clause definitions, custom assembly hooks, op traits, verifier flags, region verifiers, and interfaces such as `BlockArgOpenMPOpInterface`, `LoopWrapperInterface`, `ComposableOpInterface`, and `OutlineableOpenMPOpInterface`.

## Control Flow
Most control flow is declarative: operations expose regions, successors, terminators, and verifier hooks that generated C++ and dialect implementations use later. Region-bearing constructs model OpenMP structured blocks; loop wrappers recursively contain a wrapped loop; target operations bind map operands to region arguments; atomics and reductions use custom region forms to encode update, capture, combiner, initializer, and cleanup behavior.

## Dependencies
Includes LLVM op base definitions, OpenACC/OpenMP common interfaces, OpenMP clause/base TableGen files, MLIR control-flow, side-effect, enum, assembly, op-base, and symbol interfaces.

## Integration Points
This is the central ODS input for OpenMP dialect operation classes, parsers/printers, verifiers, docs, and conversion/lowering code. OpenMP transforms, offload preparation, outlining, MLIR-to-LLVM lowering, and frontends depend on these operation names, operands, region shapes, and clause encodings.

## Risks
The file encodes many OpenMP clauses through generated segment sizes and custom parsers, so operand ordering mismatches can silently break parsing, printing, or block-argument association. Region verifier contracts are critical for privatizers, reductions, target mapping, and loop wrappers. Changes to canonical-loop or transform ops can affect downstream lowering assumptions.

## Test/Build Signals
Build signals are TableGen generation of OpenMP op declarations/definitions and dialect docs. Runtime confidence should come from MLIR parser/printer tests, verifier diagnostics, OpenMP lowering tests, target offload tests, and atomic/reduction/privatization round trips.
