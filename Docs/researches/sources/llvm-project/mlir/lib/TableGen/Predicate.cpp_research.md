# Research: sources/llvm-project/mlir/lib/TableGen/Predicate.cpp

## Purpose
This file implements predicate wrappers and logical predicate composition for MLIR TableGen constraints. It turns `CPred` and `CombinedPred` records into C++ condition expressions, with support for boolean simplification, leaf substitution, and concatenation.

## Important APIs/data structures
`Pred` is the base wrapper around a TableGen predicate record. `CPred` exposes raw C predicate expressions. `CombinedPred` exposes a combiner kind and child predicates. Specialized wrappers include `SubstLeavesPred` and `ConcatPred`.

Internally, `PredCombinerKind` classifies leaf/and/or/not/substitute/concat/true/false nodes. `PredNode` represents a predicate tree allocated in a bump allocator and carries children, expression text, and concat prefix/suffix.

## Control Flow
`Pred::getCondition()` dispatches to `CombinedPred` or `CPred`. Combined predicates build a predicate tree from records, applying accumulated leaf substitutions from innermost to outermost. Ground-truth propagation simplifies nodes known true or false, preserving substitution boundaries. Remaining helpers combine child expressions for binary logical operators, not, and concat. `CombinedPred::getConditionImpl()` orchestrates tree construction, simplification, and final expression rendering.

## Dependencies
The implementation depends on `mlir/TableGen/Predicate.h`, LLVM `SmallPtrSet`, `StringExtras`, `StringSwitch`, TableGen records, and LLVM fatal diagnostics.

## Integration Points
`Constraint.cpp` obtains `Pred` objects from constraints, and many generators call `getConditionTemplate()` to embed predicate conditions in verifier, builder, and rewrite code. `CodeGenHelpers.cpp` relies on this expression text before running TableGen placeholder formatting.

## Risks
Predicate combination is expression-string based, not AST/C++ semantic analysis. Substitution boundaries can prevent some simplifications. The combiner kind mapping must remain synchronized with TableGen predicate combiner records, and unsupported combiner names would produce invalid behavior.

## Test/build signals
Constraint and predicate TableGen tests are the main signals. Generated verifier compilation catches malformed C++ expressions; output tests catch simplification and substitution changes.
