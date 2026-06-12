# Research: sources/llvm-project/mlir/lib/Conversion/PDLToPDLInterp/PredicateTree.h

## Purpose
Declares the matcher tree IR used between predicate extraction and PDLInterp lowering. It gives the converter a compact control-flow structure independent of the eventual interpreter operations.

## Important APIs/data structures
`PositionalPredicate` combines a `Position`, a question qualifier, and an answer qualifier. `MatcherNode` is the polymorphic base with position, question, failure node, and type ID. Derived nodes are `BoolNode`, `SwitchNode`, `SuccessNode`, and `ExitNode`. `SwitchNode::ChildMapT` uses `MapVector` for deterministic answer-to-child ordering.

## Control Flow
`MatcherNode::generateMatcherTree` is the top-level factory. Boolean nodes branch to success or failure, switches branch by qualifier answer and fall through to failure, success nodes record matched PDL patterns while keeping a failure continuation for subsequent matches, and exit nodes mark matcher finalization.

## Dependencies
Includes local `Predicate.h`, PDL ops, and LLVM `MapVector`. It forward-declares `ModuleOp` and `MatcherNode` interactions with `PredicateBuilder` and `DenseMap<Value, Position *>`.

## Integration Points
Implemented in `PredicateTree.cpp` and consumed in `PDLToPDLInterp.cpp`. The type ID methods support LLVM-style `isa`/`dyn_cast` in matcher generation.

## Risks
Ownership is through `std::unique_ptr`, so moving child/failure nodes is central to graph construction. `SuccessNode` is not terminal; treating it as terminal would lose later match attempts. Switch child ordering can affect deterministic bytecode output.

## Test/build signals
Compilation checks the node API and type IDs. Tests should validate that matcher generation can handle shared predicates, boolean folding, multiple successful patterns, and correct failure continuation to an exit node.
