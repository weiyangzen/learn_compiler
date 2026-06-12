# Research: sources/llvm-project/mlir/include/mlir/Interfaces/FunctionInterfaces.h

## Purpose
This header provides C++ implementation utilities for `FunctionOpInterface` plus the generated interface declarations. It centralizes manipulation and verification of function-like operation signatures, argument attributes, result attributes, and body invariants.

## Important APIs/Data Structures
The `function_interface_impl` namespace declares helpers such as `getArgAttrDict`, `getResultAttrDict`, `setAllArgAttrDicts`, `setAllResultAttrDicts`, `insertFunctionArguments`, `insertFunctionResults`, `eraseFunctionArguments`, `eraseFunctionResults`, `setFunctionType`, `setArgAttrs`, `setResultAttrs`, and templated attr set/remove helpers. It also defines `verifyTrait`.

## Control Flow
Generated interface methods delegate signature mutation and attr dictionary updates to these helpers. `verifyTrait` checks op-specific type invariants, validates `arg_attrs` and `res_attrs` arrays, verifies dialect-prefixed argument/result attributes through dialect hooks, enforces exactly one body region, then calls `verifyBody`.

## Dependencies
The header includes MLIR builders, builtin types, op definitions, symbol table support, type utilities, call interfaces, `BitVector`, and `SmallString`. It includes generated `FunctionInterfaces.h.inc` at the end.

## Integration Points
Function-like dialect ops use this header through generated op classes and custom implementations. Symbol handling, callable behavior, region argument verification, dialect attribute verification, parser/printer utilities, and signature update methods all converge here.

## Risks
Signature mutation is intentionally dangerous unless entry block arguments and attribute arrays are kept in sync. Attribute dictionaries must contain only dialect attributes; missing prefixes or invalid dialect-specific attributes fail verification. Incorrect array sizes for argument/result attrs are a common verifier failure.

## Test/Build Signals
Tests should cover inserting/erasing args/results, updating function types, attr dictionary size validation, dialect attr verification hooks, external functions, and body entry block type mismatches. Build success requires generated interface headers and definitions plus the utility implementations.
