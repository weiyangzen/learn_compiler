# Research: sources/llvm-project/mlir/include/mlir/IR/Constraints.td

## Purpose
`Constraints.td` defines the foundational TableGen model for predicates and constraints used by MLIR verifiers, operation definitions, and rewrite patterns.

## Important APIs/Data Structures
- `Pred` is the abstract predicate base.
- `CPred` wraps an opaque C++ expression and supports contextual placeholders such as `$_builder`, `$_op`, and `$_self`.
- `PredCombinerKind` records model predicate combiners: and, or, not, substitute leaves, and concatenate.
- `CombinedPred`, `And`, `Or`, `Neg`, `SubstLeaves`, and `Concat` compose predicate trees.
- `TruePred` and `False` are empty and/or predicate constants.
- `Constraint` attaches a predicate to a user-readable summary.
- `AttrTypeConstraint`, `TypeConstraint`, `AttrConstraint`, `PropConstraint`, `RegionConstraint`, and `SuccessorConstraint` classify constraints for TableGen backends.

## Control Flow
The file is declarative. Downstream TableGen records build predicate trees using `CPred` leaves and combiners. Backends lower those trees into C++ expressions for op verification, pattern matching, attribute/type constraint functions, property verification, region verification, or successor verification. Placeholder substitution happens in the backend based on the context where the constraint is attached.

## Dependencies
- Includes `mlir/IR/Utils.td`.
- Depends on MLIR TableGen backends that understand the predicate tree structure and `PredCombinerKind` values.
- `CPred` contents are C++ snippets that depend on the generated use site providing appropriate types for placeholders.

## Integration Points
- `CommonTypeConstraints.td` and `CommonAttrConstraints.td` derive almost all reusable MLIR constraints from these classes.
- Operation definitions use derived constraints for operands, results, attributes, properties, regions, and successors.
- Pattern descriptions use constraints to match source IR and refine rewrite applicability.
- Generated diagnostics use `Constraint.summary` for human-readable verifier messages.

## Risks
- `CPred` strings are opaque to TableGen type checking; invalid C++ is detected only after code generation.
- Placeholder types are only guaranteed to be the relevant base type, so predicates that assume a derived type must include or be composed after an `isa`/kind check.
- `SubstLeaves` is plain string substitution, not structural or regex matching, so overly broad patterns can rewrite unintended text.
- Empty `And` means true and empty `Or` means false; this is useful but can surprise readers when lists are computed dynamically.

## Test/Build Signals
- Successful generation and compilation of op verifiers and pattern matchers validates predicate lowering.
- Constraint-specific tests should check both successful verification and emitted summaries on failure.
- Build failures usually surface as generated C++ errors near expanded predicates.
