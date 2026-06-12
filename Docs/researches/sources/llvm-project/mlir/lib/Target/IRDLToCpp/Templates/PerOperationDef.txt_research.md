# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/Templates/PerOperationDef.txt

## Purpose
Template for generated operation method definitions, including custom generated build definitions, generic builders, create wrappers, verifier helpers, and type ID definitions.

## Important APIs/data structures
Expands `__OP_VERIFIER_HELPERS__`, `__OP_BUILD_DEFS__`, the generic `build` overload taking type/value ranges, `create` overloads, `__OP_VERIFIER__`, and `MLIR_DEFINE_EXPLICIT_TYPE_ID`.

## Control Flow
Rendered once per operation during definition generation. The specific builder definitions and verifier body are generated in C++ strings before this template is rendered.

## Dependencies
Requires matching declarations from `PerOperationDecl.txt` and MLIR `OpBuilder`, `ImplicitLocOpBuilder`, `OperationState`, `TypeRange`, and `ValueRange` APIs.

## Integration Points
Inserted before the dialect definition so operation classes exist when the dialect registers operations.

## Risks
Generic builders assert exact operand/result counts and add a fixed number of regions. Verifier quality depends on `IRDLToCpp.cpp`, which currently only implements limited region checks.

## Test/build signals
Tests should compile both named-argument and range builders, check generated `create` wrappers, and verify that unsupported or malformed region constraints produce useful errors.
