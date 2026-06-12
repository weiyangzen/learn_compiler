# Research: sources/llvm-project/mlir/tools/mlir-tblgen/AttrOrTypeDefGen.cpp

## Purpose
This file implements MLIR TableGen backends for generating C++ attribute and type definition declarations/definitions, parser/printer dispatch, storage classes, builders, verifiers, accessors, interface method declarations, mnemonic aliases, and standalone attribute/type constraint functions.

## Important APIs/data structures
- `collectAllDefs` filters `AttrDef` or `TypeDef` records by selected dialect and enforces single-dialect generation when no dialect is selected.
- `DefGen` generates one attr/type C++ class and optional storage class from an `AttrOrTypeDef`.
- `DefGenerator`, `AttrDefGenerator`, and `TypeDefGenerator` generate groups of defs and dispatch code.
- `Method`, `Class`, `ParentClass`, `Constructor`, `Field`, and related TableGen C++ class helpers construct emitted C++.
- `emitParsePrintDispatch`, `needsLeadingSpace`, and dialect dispatch templates generate default parser/printer helpers.
- Constraint helpers generate `gen-*-constraint-{decls,defs}` functions from `TypeConstraint` and `AttrConstraint` records with `cppFunctionName`.
- `GenRegistration` instances register `gen-attrdef-*`, `gen-typedef-*`, and constraint backends.

## Control flow
Generator registration callbacks instantiate the appropriate generator and emit declarations or definitions. For each def, `DefGen` validates named parameters, creates optional storage class state, builds parent class templates and traits, emits declarations, builders, names, dialect names, verifiers, parser/printer methods, accessors, interface methods, alias methods, finalizes the class, and emits storage if requested. Definition emission also writes def lists, generated parser/printer dispatch, per-def definitions, explicit TypeID definitions, and dialect default parser/printer methods when requested.

## Dependencies
It depends on MLIR TableGen wrappers for attr/type defs, interfaces, traits, classes, format generation, and C++ generation utilities. It also depends on LLVM TableGen records, command-line options, error reporting, string sets, and formatting utilities.

## Integration points
This is a core `mlir-tblgen` backend used by dialect authors defining custom attributes and types in ODS. It integrates declarative assembly formats with generated parse/print methods, dialect default parser/printer dispatch, extensible dialect dynamic dispatch, TypeID specialization, storage uniquing, and constraint function generation.

## Risks
Generated builder signatures can conflict; the file detects redundant builders and emits fatal diagnostics with both signatures. Raw `APInt` parameters require custom comparators to avoid equality assertions on different bit widths. The `needsLeadingSpace` heuristic inspects raw format strings and may need updates if format syntax changes. Filtering constraints to the main TableGen file avoids generating functions for included constraints but can surprise users expecting include-derived functions.

## Test/build signals
Signals include successful `mlir-tblgen` runs for `-gen-attrdef-decls`, `-gen-attrdef-defs`, `-gen-typedef-decls`, `-gen-typedef-defs`, and constraint backends. Generated code should compile, parse/print registered mnemonics, verify invariants, provide storage uniquing, and expose explicit TypeID declarations/definitions.
