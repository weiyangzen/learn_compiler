# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/consts.rs

## Purpose
This file defines backend hooks for constructing constants and translating MIR/interpreter scalars into backend values.

## Important APIs/data structures
`ConstCodegenMethods` exposes null, undef, poison, bool, integer, float, string, struct, vector, scalar conversion, constant inspection, and constant pointer byte-offset methods. It uses backend `Type`/`Value`, `rustc_abi::Scalar`, and interpreter `Scalar`.

## Control flow
There is no implementation logic here. Shared codegen requests constants through this trait, and backends provide the appropriate IR-level representation. `const_to_opt_uint` and `const_to_opt_u128` allow shared code to specialize when a backend value is known constant.

## Dependencies
Dependencies include `rustc_abi`, MIR interpreter scalars, and `BackendTypes`.

## Integration points
`PlaceRef::len`, rvalue repeat/memset optimizations, tag generation, size/alignment calculations, and builder defaults all rely on these constructors. Backend contexts implement it as part of `CodegenMethods`.

## Risks
The distinction among undef, poison, and ordinary constants is semantically important for uninitialized memory and UB-only paths. Scalar range and niche representation must match layout metadata. Constant inspection must be conservative when values are not statically known.

## Test/build signals
Signals include constant codegen tests, uninit/poison behavior tests, enum niche tests, vector/aggregate constant tests, and backend IR tests for pointer offsets and string constants.
