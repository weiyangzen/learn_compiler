# Research: sources/llvm-project/mlir/tools/tblgen-to-irdl/OpDefinitionsGen.cpp

## Purpose
`OpDefinitionsGen.cpp` implements the `gen-dialect-irdl-defs` backend for `tblgen-to-irdl`. It converts selected TableGen type, attribute, and operation definitions into an MLIR module containing IRDL dialect definitions.

## Important APIs/Data Structures
The backend uses `selectedDialect`, a required command-line option. It builds IRDL using `MLIRContext`, `OpBuilder`, `ModuleOp`, `irdl::DialectOp`, `irdl::OperationOp`, `irdl::TypeOp`, `irdl::AttributeOp`, and constraint ops such as `AnyOp`, `IsOp`, `BaseOp`, `AnyOfOp`, `AllOfOp`, `CPredOp`, `OperandsOp`, `ResultsOp`, `AttributesOp`, and `RegionsOp`. It reads `tblgen::Operator`, `TypeDef`, `AttrDef`, `Constraint`, `Pred`, `Region`, and `NamedTypeConstraint`.

## Control Flow
Primitive helpers translate known TableGen predicates to MLIR types or IRDL constraints. `createTypeConstraint`, `createAttrConstraint`, and `createRegionConstraint` recursively handle optional/variadic wrappers, confined constraints, type/attr definitions, builtin type/attr families, and fallback C predicates. `createIRDLOperation` creates an IRDL op, derives names for operands/results/regions, encodes variadicity, and emits IRDL operand/result/attribute/region declarations. `emitDialectIRDLDefs` creates a module, inserts an `irdl::DialectOp`, then emits selected dialect type, attribute, and operation definitions before printing the module.

## Dependencies
Dependencies include MLIR IR, builders, diagnostics, builtin attributes/types, the IRDL dialect, and TableGen wrappers for attr/type/operator metadata. LLVM command-line support supplies the required `-dialect` option.

## Integration Points
The backend is registered as `gen-dialect-irdl-defs`. It is linked into the `tblgen-to-irdl` executable and writes textual MLIR IRDL to the provided output stream.

## Risks
Only a subset of TableGen constraints is structurally translated; unsupported cases become `irdl::CPredOp`, preserving C predicates but reducing pure IRDL portability. Optional attributes are skipped in operation emission. Several builtin names are matched by record name strings, so new type records require explicit handling or fallback behavior. The selected dialect option is required and filters all emitted definitions.

## Test/Build Signals
Build signals include successful linking with `MLIRIRDL` and compilation of the generator. Functional signals include running `tblgen-to-irdl -gen-dialect-irdl-defs -dialect=<name>` and parsing/verifying the printed IRDL module.
