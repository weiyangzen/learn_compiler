# Research: sources/llvm-project/mlir/include/mlir/Dialect/Ptr/IR/PtrAttrDefs.td

## Purpose
Declares pointer dialect attributes for raw addresses, null pointers, generic memory space, and pointer data layout specs.

## Important APIs/Data Structures
`Ptr_Attr` is the base attribute template. `AddressAttr` is typed by `PtrType` and stores an `APInt` address. `GenericSpaceAttr` implements `MemorySpaceAttrInterface`. `NullAttr` is a typed pointer null. `SpecAttr` stores pointer size, ABI alignment, preferred alignment, and optional index bitwidth with `kOptionalSpecValue`.

## Control Flow
The file is declarative. Generated verifiers enforce `SpecAttr` constraints and typed attribute requirements. Generated builders infer context from pointer types where appropriate.

## Dependencies
Includes pointer dialect definitions, memory-space interfaces, attr/type base definitions, and builtin attribute interfaces.

## Integration Points
`PtrAttrs.h` exposes generated classes. Pointer constants use `AddressAttr` and `NullAttr`; pointer type memory spaces use `GenericSpaceAttr`; data-layout integration uses `SpecAttr`.

## Risks
`SpecAttr` verification is target-sensitive: size/alignment fields must be byte-divisible and preferred alignment must be valid relative to ABI alignment. Typed attrs must agree with pointer types, or constants become ill-typed.

## Test/Build Signals
TableGen attribute generation and compilation are base signals. Parser/printer and verifier tests for `#ptr.address`, `#ptr.null`, `#ptr.generic_space`, and `#ptr.spec` validate behavior.
