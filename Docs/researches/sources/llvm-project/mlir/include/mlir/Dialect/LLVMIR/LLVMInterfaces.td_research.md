# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/LLVMInterfaces.td

## Purpose

`LLVMInterfaces.td` defines the LLVM dialect's generated operation, type, and attribute interfaces. These interfaces provide common APIs for flags, metadata, intrinsic conversion, pointer element sizing, recursive debug types, address spaces, and target descriptions.

## Important APIs and Data Structures

- Operation interfaces include `FastmathFlagsInterface`, `IntegerOverflowFlagsInterface`, `ExactFlagInterface`, `DisjointFlagInterface`, `NonNegFlagInterface`, `AccessGroupOpInterface`, `AliasAnalysisOpInterface`, `DereferenceableOpInterface`, `FPExceptionBehaviorOpInterface`, `RoundingModeOpInterface`, and `OneToOneIntrinsicOpInterface`.
- `LLVM_PointerElementTypeInterface` gives LLVM pointer element-compatible types a data-layout-based size query.
- Attribute interfaces include `LLVM_DIRecursiveTypeAttrInterface`, `LLVM_LLVMAddrSpaceAttrInterface`, and `LLVM_TargetAttrInterface`.
- Several op interfaces provide default implementations based on generated op properties or conventional attribute names.

## Control Flow

ODS generates C++ interface declarations and definitions. Operations opt into interfaces in their TableGen definitions, inheriting default getters/setters and verifier hooks where provided. Conversion code can query `OneToOneIntrinsicOpInterface` to produce intrinsic calls, and data layout code can query target/address-space attributes.

## Dependencies

The file includes `mlir/IR/OpBase.td` and `mlir/Interfaces/DataLayoutInterfaces.td`. Generated signatures depend on LLVM attribute classes, enum/property types, `LLVMTypeConverter`, and rewriter APIs declared in C++ headers.

## Integration Points

LLVM op definitions use these interfaces to model common LLVM IR semantics without duplicating methods. LLVM attributes in `LLVMAttrDefs.td` implement the recursive debug type, address-space, and target interfaces. Conversion passes use the intrinsic interface to lower op-shaped intrinsics.

## Risks

Default implementations assume exact property and attribute names such as `overflowFlags`, `isExact`, `access_groups`, `alias_scopes`, `noalias_scopes`, `tbaa`, `fpExceptionBehavior`, and `roundingmode`. Operations with different storage layouts need overrides. Recursive debug type interfaces require consumers to handle unbound self references.

## Test and Build Signals

Build signals include generated op, attr, and type interface fragments. Test signals include interface method coverage on representative ops, verifier coverage for metadata interfaces, one-to-one intrinsic lowering tests, recursive debug-info attribute construction, and data layout queries for address space and target attributes.
