# Research: sources/llvm-project/mlir/lib/TableGen/Constraint.cpp

## Purpose
This file implements the `Constraint` wrapper used by MLIR TableGen generators to classify and query TableGen constraint records. It abstracts type, attribute, property, region, successor, and generic constraints behind a common API.

## Important APIs/data structures
`Constraint` stores a TableGen `Record *` and a `Kind`. It exposes predicate access through `getPredicate()`, condition text through `getConditionTemplate()`, summary/description/name helpers, `getUniqueDefName()`, `getBaseDefName()`, and optional `getCppFunctionName()`. `AppliedConstraint` packages a constraint with the bound entity name and the list of participating entities.

LLVM `DenseMapInfo<Constraint>` is specialized so constraints can be keys in uniquing maps. Equality and hashing intentionally use predicate plus summary for normal constraints rather than only record identity.

## Control Flow
Construction peels `OpVariable` records to their underlying `constraint`, then classifies the record by TableGen superclass. Invalid non-constraint records trigger a fatal error. Predicate lookup returns a null predicate when the record lacks a `predicate` field. Base-name resolution only applies to anonymous attr/type constraints, recursively checking `baseAttr` or `baseType`.

## Dependencies
The file depends on `mlir/TableGen/Constraint.h`, `mlir/TableGen/Predicate.h` through the header, and LLVM TableGen `Record` APIs. It uses LLVM fatal-error reporting for invalid records.

## Integration Points
`Constraint` is consumed throughout MLIR TableGen support: op wrappers expose operand/result/region/successor constraints, codegen helpers emit static verifier functions from them, and pattern wrappers turn DAG leaves into applied constraints.

## Risks
The `DenseMapInfo` equality model can treat distinct records with equal predicate and summary as equivalent for uniquing. Anonymous-name handling only understands attr/type base fields, so other anonymous constraint kinds retain less descriptive names. Invalid inputs abort rather than producing recoverable diagnostics.

## Test/build signals
Signals are generated verifier stability and TableGen diagnostics for malformed constraints. Build coverage comes from compiling the TableGen support library and from generator tests that exercise anonymous constraints, `OpVariable` wrappers, and uniqued verifier functions.
