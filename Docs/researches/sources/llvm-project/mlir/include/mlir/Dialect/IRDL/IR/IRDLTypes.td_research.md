# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IR/IRDLTypes.td

## Purpose

`IRDLTypes.td` declares the small set of IRDL dialect types used as handles while describing constraints. These are not user-defined dynamic types themselves; they are IRDL-internal SSA types that carry attribute/type constraints and region constraints between IRDL operations.

## Important APIs and Data Structures

- `IRDL_Type` is a local `TypeDef` base tied to `IRDL_Dialect`.
- `IRDL_AttributeType` has mnemonic `attribute` and represents a handle to an MLIR `Attribute`, including types wrapped in `TypeAttr`.
- `IRDL_RegionType` has mnemonic `region` and represents a handle to a region constraint produced by `irdl.region`.

## Control Flow

Constraint-producing operations in `IRDLOps.td` produce `!irdl.attribute` values. Schema operations such as `irdl.parameters`, `irdl.operands`, and `irdl.results` consume those handles to define where constraints apply. `irdl.region` produces `!irdl.region`, which `irdl.regions` consumes to constrain operation regions.

## Dependencies

The file includes `mlir/IR/AttrTypeBase.td` for type definition support and `mlir/Dialect/IRDL/IR/IRDL.td` for the dialect record. It depends on generated type declaration and definition machinery from MLIR TableGen.

## Integration Points

These types are referenced throughout `IRDLOps.td` as operand and result types. Runtime verification later interprets `!irdl.attribute` constraints as attribute constraints, with type constraints represented through `TypeAttr` wrapping.

## Risks

The distinction between an MLIR type and a `TypeAttr`-wrapped type is central to IRDL verification. Consumers that treat `IRDL_AttributeType` as attribute-only can mishandle type parameters. Region handles must not be confused with operation regions themselves; they are constraint descriptors.

## Test and Build Signals

Build signals include generated IRDL type classes and successful inclusion by IRDL op generation. Test signals include parsing and printing `!irdl.attribute` and `!irdl.region`, using them in valid IRDL SSA flows, and rejecting schema operations wired to the wrong handle type.
