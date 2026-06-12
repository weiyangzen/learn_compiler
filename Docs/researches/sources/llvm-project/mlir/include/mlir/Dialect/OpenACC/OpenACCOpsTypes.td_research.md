# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCOpsTypes.td

## Purpose
`OpenACCOpsTypes.td` defines the custom OpenACC dialect types used by the operation set. The types give data bounds, declare-token, and privatized-storage handles first-class MLIR type identities.

## Important APIs/Data Structures
- `OpenACC_Type` is the local TypeDef base class for OpenACC dialect types.
- `!acc.data_bounds_ty` represents normalized bounds information produced by `acc.bounds`.
- `!acc.declare_token` is returned by `acc.declare_enter` and consumed by `acc.declare_exit` to model an implicit data region.
- `!acc.private_type<T>` wraps a base type for privatized storage handles produced by `acc.privatize` and consumed by `acc.private_local`.

## Control Flow
The types are passive IR types, but they determine value flow. Data-bounds values are created before data-clause ops or recipe bodies and later unpacked through accessor ops. Declare tokens connect enter and exit operations. Private handles flow from privatization setup into per-thread/per-iteration local materialization.

## Dependencies
The file includes `AttrTypeBase.td` and `OpenACCBase.td` to bind TypeDefs to the OpenACC dialect. Operations in `OpenACCOps.td` and `OpenACCCGOps.td` depend on these type names and generated C++ classes.

## Integration Points
Parser/printer support for these types is part of the OpenACC dialect generated code. Recipe generation, data-clause verification, declare lowering, and GPU privatization passes all depend on these type identities to distinguish metadata values from normal SSA data.

## Risks
`PrivateType` carries an arbitrary `baseTy`; passes must preserve the semantic link between the handle and the storage layout used by `private_local`. `DataBoundsType` does not itself validate consistency between upper bound and extent; that belongs to `acc.bounds` verification and consumers. Declare tokens must remain single-purpose, or declare-enter/exit matching can become ambiguous.

## Test/Build Signals
Build success requires type TableGen generation and dialect registration. Tests should cover parsing and printing `!acc.data_bounds_ty`, `!acc.declare_token`, and nested `!acc.private_type<...>` forms, plus verifier/lowering tests that ensure operations accept and reject these types correctly.
