# Research: sources/llvm-project/mlir/tools/mlir-tblgen/OpDefinitionsGen.cpp

## Purpose
`OpDefinitionsGen.cpp` is the MLIR TableGen backend that emits C++ declarations and definitions for ODS operation records. It generates operation classes, operand adaptors, attribute/property accessors, builders, parsers/printers, verifier scaffolding, trait/interface hooks, bytecode property support, and optional sharded operation registration.

## Important APIs/Data Structures
- Generator registration is through `mlir::GenRegistration` for `gen-op-decls` and `gen-op-defs`.
- `OpEmitter` owns emission for one `tblgen::Operator` into an `OpClass`. Its constructor orders all generated methods and traits.
- `OpOperandAdaptorEmitter` emits the adaptor family for each op: a `detail::*GenericAdaptorBase`, templated `*GenericAdaptor<RangeT>`, and concrete `*Adaptor`.
- `OpOrAdaptorHelper` abstracts code generation differences between concrete ops and adaptors, including attribute lookup, operation availability, operand/result access snippets, and generated properties.
- `AttributeMetadata` records sorted attribute names, requiredness, optional constraints, and lower/upper lookup bounds used for subrange attribute searches.
- `StaticVerifierFunctionEmitter` is used to collect and emit reusable constraint functions for attributes, properties, types, regions, and successors.
- Key generated surfaces include `Properties`, `setPropertiesFromAttr`, `getPropertiesAsAttr`, `computePropertiesHash`, `getInherentAttr`, `setInherentAttr`, `populateInherentAttrs`, `verifyInherentAttrs`, `readProperties`, and `writeProperties`.
- Constant code templates define important behavior for segment-size handling, value-range calculation, builder bodies, property bytecode compatibility, and attribute subrange lookup.

## Control Flow
Top-level entry points call `getRequestedOpDefinitions(records)`, then emit either declarations or definitions. Declaration generation writes forward declarations, wraps class declarations in `GET_OP_CLASSES`, collects verifier constraints, and emits adaptor/op declarations. Definition generation emits local verifier helpers, then writes class definitions under `GET_OP_CLASSES` or per-shard guards.

For each operation, `OpEmitter` initializes `OpClass`, adds structural size traits, emits attribute name accessors, optional `OpAsmOpInterface`, the operation name getter, named operand/result/region/successor accessors, properties support, property and attribute getters/setters/removers, builders, default-population helpers, parse/print declarations, verifier methods, custom verifier declarations, canonicalizer/folder declarations, type inference methods, interface methods, declarative assembly format support via `generateOpFormat`, and side-effect interface methods.

Property emission first builds a unified ordered list of non-derived inherent attributes, explicit ODS properties, and synthetic operand/result segment-size properties. It then generates conversion between property structs and dictionary attributes, property hashing, inherent attribute accessors, generic-syntax verification helpers, and bytecode readers/writers. Segment-size properties carry compatibility paths for legacy `operand_segment_sizes` and `result_segment_sizes` attributes around bytecode version 6.

Adaptor generation mirrors much of the op surface without requiring a concrete operation instance. It emits base storage for attributes, optional operation name, properties, and regions; templated operand access; constructors from ranges, property refs, bases, and ops; named operand and region accessors; attribute/property getters; and an adaptor `verify(Location)` method for op-independent checks.

Builder generation combines custom builders from ODS with default builder families. The default families cover separate result/operand/attribute parameters, collective result/operand/attribute parameters, property-struct variants, inferred result types through `InferTypeOpInterface`, same-operands-and-results builders, and first-attribute-derived result type builders.

## Dependencies
This file depends heavily on local tblgen generator utilities: `CppGenUtilities.h`, `OpClass.h`, `OpFormatGen.h`, and `OpGenHelpers.h`. It uses MLIR TableGen wrappers for arguments, attributes, builders, classes, codegen helpers, formats, interfaces, operators, properties, regions, side effects, successors, and traits. LLVM dependencies include ADT containers, casting, formatting, debug/error support, raw streams, and TableGen `Record`/`RecordKeeper`.

## Integration Points
- The generated declaration and definition files are consumed by dialect operation headers and implementation files through `GET_OP_CLASSES`, `GET_OP_LIST`, and shard-specific `GET_OP_DEFS_N` guards.
- It integrates with ODS records via `tblgen::Operator`, `NamedAttribute`, `NamedProperty`, `NamedTypeConstraint`, `NamedRegion`, `NamedSuccessor`, `Builder`, traits, and interfaces.
- It integrates with MLIR runtime operation registration by emitting `RegisteredOperationName::insert<Op>(*dialect)` and sharded `register<Dialect>Operations<N>` hooks.
- It connects generated ops to MLIR verification, folding, canonicalization, parsing/printing, bytecode property encoding, derived attributes, `OpAsmOpInterface`, side-effect interfaces, and `InferTypeOpInterface`.
- It relies on `OpFormatGen` to add generated parsers/printers for declarative assembly formats after core class methods are prepared.

## Risks
- `OpOrAdaptorHelper::hasProperties()` currently always returns true, so generated paths assume the properties infrastructure even for ops without explicit ODS properties. Changes here have broad ABI and generated-code impact.
- Segment-size support is load-bearing. Operand/result variadic access, mutable ranges, builders, properties, and bytecode compatibility all depend on consistent synthetic property names and legacy attr handling.
- Multiple variadic operands or results must have either same-size or attr-sized traits. Missing or conflicting traits produce fatal TableGen errors.
- Builder overload generation is sensitive to optional/default-valued attributes, raw-value attribute overloads, inferred attributes, successors, and variadic regions; small signature changes can introduce ambiguous or pruned methods.
- Attribute/property verifier generation skips checks requiring `$_op` for adaptors, assumes default values are valid, and depends on sorted attributes for subrange lookup.
- Derived attributes may be non-materializable; the generator warns and emits runtime error paths for `materializeDerivedAttributes`.
- Type inference generation rejects properties as type-inference sources and depends on a DAG-like inferred-result graph.
- Method overlap is treated as fatal in many generated paths through `ERROR_IF_PRUNED`, so new generated methods must avoid name/signature collisions with traits, interfaces, and user extra declarations.

## Test/Build Signals
Useful build signals are successful `mlir-tblgen -gen-op-decls` and `-gen-op-defs` runs for dialects using attributes, properties, derived attrs, custom builders, declarative formats, variadic operands/results, regions, successors, side effects, folders, canonicalizers, and interfaces. Sharded generation should be checked by exercising multiple `GET_OP_DEFS_N` guards and registration hooks.

Focused tests should cover generated builders and accessors for optional, variadic, variadic-of-variadic, same-size, and attr-sized segment cases; property conversion to/from `DictionaryAttr`; bytecode read/write compatibility for segment sizes; adaptor verification versus op verification; inferred result type builders; generated parse/print behavior; and operation registration in both normal and sharded modes.
