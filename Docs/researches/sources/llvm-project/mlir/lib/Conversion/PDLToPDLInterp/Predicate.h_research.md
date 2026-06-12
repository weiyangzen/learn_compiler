# Research: sources/llvm-project/mlir/lib/Conversion/PDLToPDLInterp/Predicate.h

## Purpose
Declares the predicate model used to convert PDL patterns into matcher trees. It represents match state as uniqued positions, questions, and answers, then exposes `PredicateBuilder` helpers for constructing canonical predicate pairs.

## Important APIs/data structures
`Predicates::Kind` orders position, question, and answer kinds. `PredicateBase` provides storage-uniquer integration for keyed and singleton predicates. Position classes include operation, operand, operand group, attribute, result, result group, type, literal, users, foreach, and native-constraint result positions. Qualifier classes include boolean, attribute, type, operation name, unsigned, equality, count, and native-constraint predicates. `PredicateUniquer` registers all storage types. `PredicateBuilder` is the public factory layer.

## Control Flow
The header defines construction, uniquing, hashing, parent relationships, and lightweight accessors. Runtime control flow is mostly in sibling files, but the declared object graph controls traversal: positions form parent chains, questions describe queries on positions, and answers describe expected branch outcomes.

## Dependencies
Uses MLIR `StorageUniquer`, `MLIRContext`, `OperationName`, `PatternMatch`, `Type`, `Attribute`, `StringAttr`, LLVM hashing, and casting infrastructure.

## Integration Points
Consumed by `PredicateTree.cpp` to collect and order predicates and by `PDLToPDLInterp.cpp` to materialize positions into PDLInterp operations. `RootOrdering` interacts with the values whose positions are built here.

## Risks
The order of `Predicates::Kind` is part of the cost model and tie-breaking behavior. Key types that contain `ArrayRef` or `StringRef` must copy into allocator-owned storage, as `ConstraintQuestion` does. Literal type/attribute positions bypass parent traversal, so callers must only request them for constants.

## Test/build signals
Build failures usually indicate missing storage registration or hash support. Tests should cover uniquing, native constraints with multiple results, variadic operand/result groups, literal attributes/types, and equality predicates that compare revisited PDL values.
