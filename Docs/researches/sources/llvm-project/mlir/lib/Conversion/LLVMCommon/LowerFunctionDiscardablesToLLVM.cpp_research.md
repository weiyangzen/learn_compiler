# Research: sources/llvm-project/mlir/lib/Conversion/LLVMCommon/LowerFunctionDiscardablesToLLVM.cpp

## Purpose
This file lowers discardable attributes from a generic function operation into the property and attribute model expected by `LLVM::LLVMFuncOp`.

## Important APIs/data structures
The central API is `mlir::lowerDiscardableAttrsForLLVMFunc(FunctionOpInterface funcOp, Type llvmFuncType)`, returning `FailureOr<LoweredLLVMFuncAttrs>`. It fills `LoweredLLVMFuncAttrs::properties` and `discardableAttrs`.

## Control Flow
The function seeds LLVM function properties with symbol name and converted function type. It builds a set of LLVM function ODS attribute names, iterates over discardable attributes, discards unprefixed attributes that collide with LLVM inherent names, converts `llvm.*`-prefixed inherent attributes into typed properties, and preserves all other discardable attributes. It validates collected inherent attributes by calling `LLVM::LLVMFuncOp::setPropertiesFromAttr`.

## Dependencies
It depends on function interfaces, LLVM function op property APIs, DenseSet, and debug logging.

## Integration Points
Function-to-LLVM lowerings use this helper when replacing function-like operations with `llvm.func`, preserving non-inherent discardable attrs while moving LLVM-specific ones into properties.

## Risks
Incorrect attribute prefixes can silently discard conflicting LLVM-specific discardable attributes. Invalid inherent attributes cause failure and should surface as conversion failure.

## Test/build signals
Tests should cover preservation of unrelated discardable attrs, conversion of `llvm.*` attributes to properties, rejection of invalid LLVM property dictionaries, and debug behavior for unprefixed collisions.
