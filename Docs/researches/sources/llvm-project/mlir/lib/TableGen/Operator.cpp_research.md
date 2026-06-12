# Research: sources/llvm-project/mlir/lib/TableGen/Operator.cpp

## Purpose
This file implements the central `Operator` wrapper for MLIR operation TableGen records. It converts an op record into structured operands, attributes, properties, results, regions, successors, traits, builders, naming helpers, and inferred-result-type metadata for downstream code generators.

## Important APIs/data structures
`Operator` exposes operation identity (`getOperationName()`, C++ class/adaptor names, namespace), argument/result ranges, traits, attributes, operands, regions, successors, builders, assembly format, docs, folder/property-encoding flags, and accessor name helpers. Supporting structures include `NamedTypeConstraint`, `NamedAttribute`, `NamedProperty`, `NamedRegion`, `NamedSuccessor`, `OperandAttrOrProp`, and `InferredResultType` from the header.

The file also implements `VariableDecoratorIterator::unwrap()` and maps arguments to operand/attribute/property categories for generator use.

## Control Flow
Construction derives the C++ class name from the TableGen def name, stores namespace and dialect, calls `populateOpStructure()`, then validates invariants. Population reads the `arguments` DAG, classifies each argument as type constraint, attr, or property, stores native and derived attributes, then builds the unified argument vector after storage is stable. Results, successors, traits, regions, and builders are then parsed in order.

Trait handling recursively expands `TraitList` and base interfaces, deduplicates trait initializers, and verifies dependent traits appear earlier. `populateTypeInferenceInfo()` checks for the infer-type interface, skips unsupported result shapes, handles special same-type traits, constructs an inference graph from `TypesMatchWith`, `ShapedTypeMatchesElementCountAndTypes`, and `AllTypesMatch`, propagates a fixed point, and appends the infer interface trait when all result types can be inferred.

`assertInvariants()` detects duplicate names across operands, results, regions, and successors and rejects generated accessor names that would overlap important operation APIs.

## Dependencies
This file depends on MLIR TableGen wrappers for `Argument`, `Predicate`, `Trait`, and `Type`, plus LLVM ADT algorithms, `TypeSwitch`, diagnostics, and TableGen `Record` structures. It is tightly coupled to MLIR op-definition TableGen classes and fields.

## Integration Points
Nearly every MLIR op generator consumes `Operator`: op definitions, adaptors, builders, verifiers, parser/printer generation, documentation, and pattern codegen. `Pattern.cpp` constructs `Operator` instances when DAG nodes refer to dialect ops. `CodeGenHelpers.cpp` walks `Operator` instances to collect constraints.

## Risks
This file encodes many schema invariants as fatal errors, so malformed TableGen records abort generation. Inference logic is complex and conservative; changes to trait semantics can silently affect generated builder overloads and inferred type support. Accessor-overlap checks protect generated APIs but can reject previously accepted op names.

## Test/build signals
The strongest signals are MLIR op TableGen tests, generated op definition diffs, and compilation of generated dialects. Bugs often surface as `mlir-tblgen` fatal errors, missing/extra builders, wrong adaptor names, or generated C++ accessor conflicts.
