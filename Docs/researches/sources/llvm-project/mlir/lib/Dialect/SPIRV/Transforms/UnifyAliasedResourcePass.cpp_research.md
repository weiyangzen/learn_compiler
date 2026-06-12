# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Transforms/UnifyAliasedResourcePass.cpp

## Purpose
This file implements a pass that unifies multiple SPIR-V global resources marked as aliased and bound to the same descriptor set/binding into one canonical resource, rewriting accesses accordingly.

## Important APIs/data structures
`Descriptor` is `(set, binding)`. `AliasedResourceMap` groups aliased `spirv::GlobalVariableOp`s. `ResourceAliasAnalysis` records resource groups, canonical resources, descriptor mapping, and scalar/vector runtime-array element types. Conversion patterns rewrite variables, address-of ops, access chains, loads, and stores.

## Control flow
The analysis collects `aliased` globals with descriptor set and binding attributes, verifies each has type `!spirv.ptr<!spirv.struct<!spirv.rtarray<...>>>`, and chooses a canonical resource based on compatible scalar/vector bit widths. The pass optionally exits unless targeting WebGPU, Metal, or Vulkan on Apple devices. Dialect conversion marks only non-unified ops legal, erases non-canonical globals, rewrites address-of to canonical symbols, adjusts access-chain indices for bit-width/vector shape changes, and bitcasts or composes/decomposes loads/stores as needed. After conversion, singleton aliased groups lose the `aliased` attribute.

## Dependencies
The file depends on SPIR-V dialect/ops/types/target ABI helpers, MLIR builders, symbol table, dialect conversion, builtin attributes/types, and LLVM dense maps/STL helpers.

## Integration points
This pass supports translation paths with resource aliasing limitations, especially WGSL/MSL-related targets. It relies on descriptor metadata created by ABI lowering or earlier resource modeling.

## Risks
Only runtime-array-in-single-field-struct resources are supported. Odd vector sizes, incompatible bit-width divisibility, unsupported load/store shape changes, and non-address-of pointer bases are rejected. Some conversions assume little-endian bitcast/component ordering. Store rewriting is narrower than load rewriting and only handles same-bitwidth scalar cases.

## Test/build signals
Tests should cover canonical selection among scalars/vectors, descriptor grouping, pass gating by target API/vendor, erased globals, index scaling, scalar-to-vector indexing, load reconstruction, bitcast cases, failed unsupported groups, and aliased attribute cleanup.
