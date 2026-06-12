# Research: sources/llvm-project/mlir/lib/IR/ExtensibleDialect.cpp

## Purpose

`ExtensibleDialect.cpp` implements runtime-extensible MLIR dialects. It allows dialects to register dynamic types, dynamic attributes, and dynamic operations with runtime parsers, printers, verifiers, folders, canonicalization hooks, and default attribute population. It also implements `DynamicDialect`, a self-owning dialect class populated through `DialectRegistry::insertDynamic()`.

## Important APIs/data structures

- `DynamicTypeDefinition`, `DynamicAttrDefinition`, and `DynamicOpDefinition` describe runtime-defined type, attribute, and operation behavior.
- `DynamicTypeStorage` and `DynamicAttrStorage` store definition pointers plus attribute parameter arrays in the type/attribute uniquers.
- `DynamicType::get`, `getChecked`, `parse`, `print`, `getTypeDef`, and `getParams` manipulate dynamic type instances.
- `DynamicAttr::get`, `getChecked`, `parse`, `print`, `getAttrDef`, and `getParams` manipulate dynamic attribute instances.
- `ExtensibleDialect` registers dynamic components and marks itself with an internal `IsExtensibleDialect` interface.
- `DynamicDialect` marks itself with `IsDynamicDialect` and provides generic parsing/printing for registered dynamic types and attributes.
- Shared `typeOrAttrParser` and `typeOrAttrPrinter` implement default `<attr, ...>` parameter syntax.

## Control Flow

Dynamic type and attribute definitions are created with a name, owning extensible dialect, verifier, and optional parser/printer. Registration checks that the definition belongs to the target dialect, stores it by `TypeID`, records its name mapping, creates an abstract type or attribute descriptor, adds it to the dialect, and registers the storage class in the corresponding uniquer.

Creating a dynamic type verifies parameters, then interns a `DynamicTypeStorage` keyed by definition pointer and parameter array. Attribute creation follows the same pattern. Parsing first looks up a definition by the parsed keyword, invokes the definition parser to collect parameters, then constructs the checked dynamic object. Printing emits the definition name and delegates parameter printing.

Dynamic operation definitions build a `RegisteredOperationName::Impl` with a full dialect-qualified name and runtime hook functions. Registration inserts the operation name into MLIR's registered operation table. `DynamicDialect` parse/print methods parse a keyword tag, dispatch to a registered dynamic definition, and emit an error if the tag is unknown.

## Dependencies

The file depends on extensible dialect declarations, attribute/type support, dialect implementation APIs, operation support, storage uniquer support, rewrite pattern hooks, and LLVM interleaved printing utilities.

## Integration Points

This file integrates with `Dialect.cpp` through dynamic dialect registration. It integrates with `MLIRContext` type and attribute uniquers, operation name registration, assembly parsing/printing, verification, folding, and canonicalization infrastructure. It is the runtime counterpart to statically generated dialect definitions.

## Risks

Runtime registration relies on unique `TypeID`s and names; duplicate definitions assert. Parser and printer callbacks must remain consistent or dynamic IR will not round-trip. Parameter arrays are attributes and must be copied into uniquer storage for stable lifetime. Dynamic operations do not support properties in this implementation, so clients expecting property storage must not use this path. Because many failures are assertions, misuse may only surface in debug builds.

## Test/build signals

Build signals include compilation of dynamic dialect support into `MLIRIR`. Tests should register dynamic types, attributes, and operations; parse and print parameterized and parameterless forms; verify parameter rejection; check duplicate-name assertions in debug builds; exercise dynamic operation parse/print/verify/fold hooks; and load dynamic dialects through `DialectRegistry::insertDynamic()`.
