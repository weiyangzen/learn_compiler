# Research: sources/llvm-project/mlir/lib/TableGen/CodeGenHelpers.cpp

## Purpose
This file implements helper routines for MLIR TableGen code emission, centered on uniqued static verifier functions for operation and pattern constraints. It reduces duplicate generated verifier code for type, attribute, property, successor, region, and rewrite-pattern constraints.

## Important APIs/data structures
The main class is `StaticVerifierFunctionEmitter`. It owns maps from `Constraint` to unique generated function names for type, attribute, property, successor, and region constraints. Public entry points include `emitOpConstraints()`, `emitPatternConstraints(ArrayRef<DagLeaf>)`, `collectOpConstraints(ArrayRef<const Record *>)`, getters such as `getTypeConstraintFn()`, and utility `buildErrorStreamingString()`.

The file also exposes `mlir::tblgen::escapeString()`. Code templates such as `typeConstraintCode`, `attrConstraintCode`, `propConstraintCode`, `successorConstraintCode`, `regionConstraintCode`, and `patternConstraintCode` define the generated verifier function skeletons.

## Control Flow
Construction computes a per-output unique label from the TableGen input filename. Collection walks `Operator` wrappers for every op def, extracts operand/result type constraints, native attributes, properties, successors, and regions, then inserts eligible constraints into per-kind maps. Pattern collection walks `DagLeaf` constraints and records type, attr, or prop constraints.

Emission formats each collected constraint through `tgfmt()` with an appropriate `FmtContext`, substitutes `$_self`, `$_op`, and `$_builder` as needed, builds diagnostic streaming text, and writes C++ static functions. Attribute/property constraints are only uniqued when placeholder expansion proves they depend only on allowed values; property constraints also need a concrete interface type and non-trivial condition.

## Dependencies
This file depends on TableGen wrappers for `Argument`, `Attribute`, `Format`, `Operator`, `Pattern`, `Property`, `Region`, and `Successor`, plus LLVM TableGen `RecordKeeper`, `Record`, diagnostics, path utilities, and format helpers.

## Integration Points
`OpDefinitionsGen` and pattern generators use this helper to emit reusable verifier functions and then call the generated names from generated op/adaptor/rewrite code. `buildErrorStreamingString()` integrates TableGen constraint summaries with generated `emitOpError()` or `notifyMatchFailure()` diagnostics.

## Risks
Constraint uniquing depends on formatted-string probing for `<no-subst-found>`, so changes in `tgfmt()` placeholder behavior can change what gets uniqued. Generated function names include sanitized input filenames; collisions are mitigated but still tied to TableGen input identity. Property handling is stricter than type handling and may skip generic constraints that cannot safely be extracted.

## Test/build signals
Expected validation comes from MLIR TableGen output tests for op verifiers and rewrite patterns, plus compiling generated verifier code. Failures usually appear as changed generated `.inc` files, missing constraint function names, or C++ compilation errors in generated op definitions.
