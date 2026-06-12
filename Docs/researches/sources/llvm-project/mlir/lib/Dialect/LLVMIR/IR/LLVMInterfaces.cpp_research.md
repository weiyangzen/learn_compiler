# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/IR/LLVMInterfaces.cpp

## Purpose
`LLVMInterfaces.cpp` implements verifier helpers and accessed-operand methods for LLVM dialect operation interfaces. It gives generic MLIR analyses a consistent way to validate LLVM metadata attributes and identify memory-accessing operands.

## Important APIs/data structures
- `isArrayOf<AttrT>()` verifies that every element of an `ArrayAttr` has a required LLVM dialect attribute type.
- `detail::verifyAccessGroupOpInterface()` validates `AccessGroupOpInterface` access group arrays.
- `detail::verifyAliasAnalysisOpInterface()` validates alias scope, noalias scope, and TBAA tag arrays.
- `detail::verifyDereferenceableOpInterface()` validates that dereferenceability metadata is attached only to single-result LLVM pointer-producing ops.
- `getAccessedOperands()` is implemented for `AtomicCmpXchgOp`, `AtomicRMWOp`, `LoadOp`, `StoreOp`, memory intrinsics, and `CallOp`.

## Control Flow
Interface verifiers cast the operation to the expected interface and inspect optional attributes. Missing optional arrays are accepted. Present arrays are checked element-by-element using `isArrayOf()`, producing an op error if a wrong attribute kind appears.

Dereferenceability verification checks only when the optional dereferenceable attribute exists; in that case the op must produce exactly one result and that result must be an `LLVMPointerType`.

Accessed-operand methods return the pointer-like operands relevant to memory behavior: load/store and atomic ops return their address pointer, memcpy/memmove return destination and source, memset returns destination, and calls filter argument operands to those with LLVM pointer type.

## Dependencies
- Depends on `LLVMInterfaces.h` for interface declarations and generated interface glue.
- Depends on `LLVMDialect.h` for concrete LLVM op classes and `LLVMPointerType`.
- Includes generated `LLVMInterfaces.cpp.inc`.
- Uses MLIR `ArrayAttr`, `Operation`, `Attribute`, and `Value` APIs.

## Integration Points
- Interface verifiers are used by operations that declare these LLVM interfaces in TableGen.
- Accessed operands feed generic memory, alias, side-effect, or transformation analyses that work over interface methods rather than concrete op classes.
- Alias-analysis metadata validation connects operation attributes to `LLVMAttrs.cpp` attribute classes such as `AliasScopeAttr`, `TBAATagAttr`, and `AccessGroupAttr`.

## Risks
- `CallOp::getAccessedOperands()` conservatively reports only pointer-typed call arguments; memory effects through globals or non-pointer metadata are not represented here.
- Attribute-array verification checks only element classes, not deeper semantic consistency such as symbol reachability or alias-scope domain relationships.
- Dereferenceable verification assumes pointer result typing is sufficient for the interface-level contract; size and nullability semantics are enforced elsewhere or downstream.

## Test/build signals
- Build requires generated `LLVMInterfaces.cpp.inc`.
- Verifier tests should cover wrong attribute kinds in access groups, alias scopes, noalias scopes, and TBAA tags.
- Interface behavior tests should cover accessed operands for load/store, atomics, memcpy/memmove/memset variants, and calls with mixed pointer and non-pointer arguments.
