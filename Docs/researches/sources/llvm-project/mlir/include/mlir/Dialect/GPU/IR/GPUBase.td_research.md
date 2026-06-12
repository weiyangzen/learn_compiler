# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/IR/GPUBase.td

## Purpose
Defines the base GPU dialect metadata, common enum attributes, dialect types, type constraints, and the async operation interface shared by GPU ops and attributes.

## Important APIs/data structures
`GPU_Dialect` establishes the `gpu` namespace, attribute/type parser defaults, discardable launch-dimension hints, and dialect utility declarations. Enums include address spaces, barrier scopes, dimensions, and dimension kinds. Types include async tokens, MMA matrices, named barriers, and sparse handle types. `GPU_AsyncOpInterface` standardizes async dependency and token access.

## Control flow
TableGen emits dialect, enum, type, and interface classes. GPU ops include this file, inherit from `GPU_Op`/`GPU_Attr` patterns elsewhere, and opt into `GPU_AsyncOpInterface` when their scheduling is token-based.

## Dependencies
Includes MLIR AttrTypeBase, EnumAttr, and OpBase TableGen definitions. The dialect declares dependency on `arith::ArithDialect`.

## Integration points
Almost every GPU IR TableGen file includes this base. `GPUDialect.h` implements the C++ types and utility methods declared here. Transforms and lowerings rely on address-space helpers and async dependency mutation.

## Risks
Address-space enum numeric values are semantic ABI for lowering. The async interface assumes ops expose operands/results with expected names. Discardable attributes such as `known_block_size` must remain compatible with bound inference and verification.

## Test/build signals
Successful TableGen should emit dialect, enum, interface, and type declarations. IR parser/printer tests should cover address spaces, barrier scopes, dimensions, async tokens, MMA types, and sparse handle types.
