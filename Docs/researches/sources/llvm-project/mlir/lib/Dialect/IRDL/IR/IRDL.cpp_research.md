# Research: sources/llvm-project/mlir/lib/Dialect/IRDL/IR/IRDL.cpp

## Purpose
Defines the IRDL dialect initialization plus parsing, printing, and verifier logic for IRDL operations, types, attributes, operands, results, regions, and attributes declarations.

## Important APIs/data structures
Key methods include `IRDLDialect::initialize`, verifiers for `DialectOp`, `OperationOp`, `TypeOp`, `AttributeOp`, `ParametersOp`, `OperandsOp`, `ResultsOp`, `AttributesOp`, `BaseOp`, `RegionOp`, and `RegionsOp`, plus custom parsers/printers for single-block regions and named value lists. It uses generated `IRDLOps`, `IRDLTypes`, `IRDLAttributes`, enums, and interfaces.

## Control Flow
Initialization registers generated ops, types, and attributes. Verifiers enforce naming rules, duplicate-name checks, symbol-reference validity for type/attribute bases, variadicity/name count consistency, attribute declaration arity, and region block-count constraints. Parser/printer helpers implement compact IRDL assembly forms.

## Dependencies
Depends on IRDL symbols, builders, builtin attributes, diagnostics, dialect implementation, extensible dialects, operation implementation, and LLVM string/set/type-switch utilities.

## Integration Points
This file is the base IR definition used by IRDL loading and verifier construction. Symbol-use verification delegates to `lookupSymbolNearDialect`.

## Risks
Naming and symbol constraints are part of IRDL's user-facing language; relaxing them can affect parser compatibility. Custom parsing for variadicity and named lists must stay synchronized with ODS assembly format declarations.

## Test/build signals
Tests should cover invalid names, duplicate operand/result/region names, base name/ref exclusivity, symbol references to types/attributes, parsing/printing round trips, and region block count validation.
