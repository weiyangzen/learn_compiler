# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IR/IRDLTraits.h

## Purpose

`IRDLTraits.h` defines custom C++ operation traits used by the IRDL dialect. Its main role is to provide a reusable verifier for operations that may contain at most one child operation of each selected type in their single region.

## Important APIs and Data Structures

- `mlir::OpTrait::AtMostOneChildOf<ChildOps...>` is a variadic trait template.
- `AtMostOneChildOf<...>::Impl<ConcreteType>::verifyTrait(Operation *)` checks immediate region children and emits an error on duplicates.
- `getOp<OpT>()` returns the unique child operation of a requested allowed child type as `std::optional<OpT>`.
- The trait relies on `TraitBase`, `OneRegion`, `cast`, and `isa`.

## Control Flow

Verification initializes a boolean slot for each permitted child op type, iterates over immediate children from `cast<ConcreteType>(op).getOps()`, maps matching children to the corresponding slot, and fails if the same slot has already been seen. Non-matching children are ignored. The helper `getOp` filters region children by operation type and returns either no value or the first match.

## Dependencies

The header depends on MLIR operation trait infrastructure from `mlir/IR/OpDefinition.h` and LLVM casting support. It expects the concrete operation to already satisfy `OneRegion`, enforced by a `static_assert`.

## Integration Points

`IRDLOps.td` exposes this trait through `ParamNativeOpTrait<"AtMostOneChildOf", ...>`, using it on IRDL type, attribute, and operation definitions to limit schema suboperations such as `irdl.parameters`, `irdl.operands`, and `irdl.results`.

## Risks

The trait only checks immediate children and intentionally does not recurse into nested regions. The compile-time `ChildOps...` list must match generated C++ op class names; incorrect lists can silently fail to protect intended cases or fail to compile. `getOp` assumes verification has enforced uniqueness.

## Test and Build Signals

Build signals include successful compilation of generated IRDL ops using the native trait. Test signals include verifier failures for duplicate immediate schema ops, acceptance of unrelated nested duplicates in deeper regions when allowed by parent ops, and correct `getOp` behavior after verification.
