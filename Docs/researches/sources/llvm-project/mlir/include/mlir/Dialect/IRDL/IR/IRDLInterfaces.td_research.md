# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IR/IRDLInterfaces.td

## Purpose
Defines IRDL op interfaces for operations that can produce constraint and region verifiers.

## Important APIs/data structures
The generic `VerifyInterface` TableGen class creates `VerifyConstraintInterface` and `VerifyRegionInterface`. Each interface declares `getVerifier`, returning a `std::unique_ptr` to either `irdl::Constraint` or `irdl::RegionConstraint`.

## Control flow
IRDL constraint operations implement one of these interfaces. During verifier construction, callers pass SSA values-to-constraints plus maps of dynamic type and attribute definitions; the operation returns a verifier object or `nullptr` on failure.

## Dependencies
Includes `mlir/IR/OpBase.td`. The generated signatures reference `Value`, `DenseMap`, `TypeOp`, `AttributeOp`, `DynamicTypeDefinition`, and `DynamicAttrDefinition`.

## Integration points
Generated declarations/definitions are configured by `IR/CMakeLists.txt` and included by `IRDLInterfaces.h`. IRDL verifier construction depends on these interfaces to remain uniform across constraint op kinds.

## Risks
The method signature is a contract between generated interfaces and verifier implementation code. Any change to dynamic definition map types must be reflected in all implementers.

## Test/build signals
TableGen should emit op interface declaration and definition includes. IRDL verifier tests should confirm ops implementing these interfaces return expected constraint or region verifier objects.
