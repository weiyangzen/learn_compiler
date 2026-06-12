# Research: sources/llvm-project/mlir/include/mlir/TableGen/Constraint.h

## Purpose
This header defines the TableGen wrapper for constraints used by MLIR operation, attribute, type, property, region, and successor generation.

## Important APIs/Data Structures
`Constraint` wraps a TableGen record and `Kind` (`CK_Attr`, `CK_Prop`, `CK_Region`, `CK_Successor`, `CK_Type`, or uncategorized). It exposes predicate, condition template, summary, description, def name, unique def name, optional C++ function name, kind, and underlying record. `AppliedConstraint` pairs a constraint with placeholder substitution symbols. A `DenseMapInfo` specialization uniques constraints by predicate and summary.

## Control Flow
Backends construct constraints from records, inspect their kind and predicate text, and emit verifier or matcher code. Applied constraints provide the symbol bindings needed to replace `$_self` and positional placeholders.

## Dependencies
It depends on `LLVM.h`, `Predicate.h`, LLVM vectors and strings, and TableGen records.

## Integration Points
Attribute, type, operator, and code generation helpers use this class for verification, diagnostics, and constraint deduplication.

## Risks
Constraints are pointer-comparable for direct equality but dense-map uniquing uses semantic fields, so callers must understand which comparison they need. Anonymous wrapper constraints need base names for stable generated names. Raw predicate snippets can reference unsupported placeholders.

## Test/Build Signals
Tests should cover each constraint kind, summary fallback, anonymous optional/variadic base naming, generated C++ function names, and deduplication of equivalent predicates with distinct descriptions.
