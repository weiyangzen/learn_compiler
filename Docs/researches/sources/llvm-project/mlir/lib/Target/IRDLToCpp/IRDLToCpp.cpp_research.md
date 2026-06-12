# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/IRDLToCpp.cpp

## Purpose
Implements the IRDL-to-C++ translator that turns one or more `irdl::DialectOp` definitions into generated C++ dialect, type, and operation declarations/definitions guarded by `GEN_DIALECT_DECL_HEADER` and `GEN_DIALECT_DEF`.

## Important APIs/data structures
`irdl::translateIRDLDialectToCpp`, `DialectStrings`, `TypeStrings`, `OpStrings`, `generateInclude`, `generateLib`, `verifySupported`, `generateOperationInclude`, `generateOpDefinition`, and template dictionaries from `mlir::irdl::detail`.

## Control Flow
The translator first verifies every dialect with `verifySupported`, derives namespace and class-name strings, emits the common header template, emits declaration blocks for each dialect, then emits definition blocks for each dialect. Declarations are built from type/op IRDL ops, while definitions add type parser/printer switches, builders, explicit type IDs, and simple region verifiers.

## Dependencies
Depends on the IRDL dialect operations, LLVM string utilities, `TypeSwitch`, raw streams, and local `TemplatingUtils.h` plus the IRDLToCpp text templates included as raw string fragments.

## Integration Points
Called by the public IRDL target API and by the translation registration file. Its generated C++ is expected to compile against MLIR dialect/type/op infrastructure and mirrors pieces of ODS-style generated APIs.

## Risks
The supported IRDL subset is intentionally small: variadic operands/results and most constraints are rejected, attributes are not modeled, builders assume fixed operand/result counts, and template placeholders are only checked in debug builds. Generated names also rely on snake-to-camel conversion and may collide for unusual IRDL symbol names.

## Test/build signals
Build coverage comes from compiling the IRDLToCpp target and any tests that invoke `mlir-translate --irdl-to-cpp`. Useful test signals include unsupported-op diagnostics, generated header/definition macro blocks, fixed arity builder assertions, type parse/print round trips, and region constraint verifier diagnostics.
