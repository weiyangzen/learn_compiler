# Research: sources/llvm-project/mlir/include/mlir/IR/OperationSupport.h

## Purpose

`OperationSupport.h` defines the core support layer used by MLIR operations and operation-adjacent APIs. It does not define `Operation` itself, but it supplies the type-erased operation-name registry, operation-construction state, property plumbing, mutable attribute-list utility, operand storage helper, operation printing flags, operation equivalence helpers, and operation fingerprinting.

## Important APIs/Data Structures

- `PropertyRef` is a type-checked wrapper around opaque property storage. It pairs a `void *` with a `TypeID` and asserts when callers cast to the wrong storage type.
- `OperationName` is the type-erased handle for registered and unregistered operation names. Its `InterfaceConcept`/`Impl` model provides hooks for folding, canonicalization patterns, traits, parsing, printing, verification, inherent attributes, and property lifecycle.
- `RegisteredOperationName` refines `OperationName` for registered operations and provides the templated `Model<ConcreteOp>` that forwards hooks to generated/concrete op APIs.
- `NamedAttrList` stores `NamedAttribute` values while tracking whether the list is sorted and whether a cached `DictionaryAttr` is available.
- `OperationState` is the stack-oriented builder payload for constructing an operation: location, name, operands, result types, attributes, successors, regions, and optional opaque properties.
- `detail::OperandStorage` manages operation operands either in trailing storage or dynamically allocated storage.
- `OpPrintingFlags` configures operation printing, including debug info, generic form, region elision, large elements/resource elision, local scope, value users, and SSA ID behavior.
- `OperationEquivalence` provides hash and structural-equivalence utilities with flags for locations, discardable attributes, properties, and commutativity.
- `OperationFingerPrint` stores a 20-byte hash fingerprint of an operation and optionally nested operations.

## Control Flow

Operation metadata access flows through `OperationName` into its `Impl`. Registered operations use `RegisteredOperationName::Model<ConcreteOp>`, which delegates to concrete op static hooks such as fold, parse, print, verify, canonicalization, property conversion, and property hashing. Unregistered operations use `UnregisteredOpModel`, whose declarations define fallback behavior implemented out of line.

Operation construction starts with an `OperationState`. Callers add operands, result types, attributes, successors, regions, and optionally properties. For properties, `getOrAddProperties<T>()` allocates owned temporary storage and records deleter/setter callbacks; `useProperties<T>()` references externally owned storage until operation creation copies it. `Operation` is a friend and consumes these fields.

Attribute lookup in `NamedAttrList` chooses between linear lookup and sorted lookup. Sorted `StringAttr` lookup switches to string binary search for large lists to avoid expensive identifier comparisons.

Equivalence and fingerprinting are exposed as static computations over `Operation`/`Region` objects. Actual traversal and hashing implementation is out of line, but the API makes operand/result hashing and value-equivalence callbacks caller-provided.

## Dependencies

The header depends on many MLIR IR support headers: attributes, blocks, builtin attributes, diagnostics, dialect registry, locations, type ranges, types, and values. It also depends on MLIR interface support and LLVM utilities including `BitmaskEnum`, `PointerUnion`, function extras, pointer traits, trailing objects, and error handling.

Several referenced classes are forward declared because their implementations live elsewhere: `Operation`, `Region`, `Pattern`, `RewritePatternSet`, `OpAsmParser`, `OpAsmPrinter`, `OperandRange`, `ResultRange`, and others.

## Integration Points

- Dialect operation registration calls `RegisteredOperationName::insert<T>()`.
- ODS-generated operation classes must provide the static hooks used by `RegisteredOperationName::Model<ConcreteOp>`.
- Pattern infrastructure integrates through `getCanonicalizationPatterns`, `RewritePatternSet`, and fold hooks.
- Assembly parsing/printing integrates through parse/print hook function types.
- The property system integrates with operation storage through `PropertyRef`, `OperationState`, inherent attribute compatibility hooks, and property-to-attribute conversion hooks.
- LLVM containers integrate through `DenseMapInfo` and `PointerLikeTypeTraits` specializations for `OperationName` and `RegisteredOperationName`.

## Risks

- Property storage is opaque and assert-checked, so incorrect `TypeID` use can produce assertion failures or undefined behavior in non-asserting contexts.
- `OperationState` owns temporary property allocations via callbacks; lifetime mistakes around `useProperties` can leave construction reading stale external storage.
- `NamedAttrList` correctness depends on maintaining sortedness/cache state when mutating attributes.
- Unregistered operations have permissive fallback behavior, so trait/interface checks must distinguish `has*` from `mightHave*`.
- Equivalence flags can intentionally ignore semantically important data such as locations, properties, or discardable attributes.

## Test/Build Signals

This is a public C++ header guarded by `MLIR_IR_OPERATIONSUPPORT_H`. It is template-heavy and participates broadly in MLIR builds. Build coverage should come from compiling operation definitions, dialect registration, parsing/printing, folding/canonicalization, property-enabled operations, and code using `OperationEquivalence`. There are no tests in this header, but errors here should surface as widespread MLIR compile failures or IR unit-test failures.
