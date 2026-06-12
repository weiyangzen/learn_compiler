# Research: sources/llvm-project/mlir/lib/Conversion/VectorToSPIRV/VectorToSPIRV.cpp

## Purpose

This file defines rewrite and conversion patterns that lower selected Vector dialect operations to SPIR-V dialect operations. It focuses on 1-D SPIR-V-compatible vectors, scalarized single-element vectors, vector construction/extraction/shuffle operations, reductions, vector loads/stores from SPIR-V memory spaces, and dot-product recognition.

## Important APIs/data structures

- `populateVectorToSPIRVPatterns` registers the main conversion patterns against a `SPIRVTypeConverter`.
- `populateVectorReductionToSPIRVDotProductPatterns` registers the integer dot-product rewrite.
- `VectorShapeCast`, `VectorBitcastConvert`, `VectorBroadcastConvert`, `VectorExtractOpConvert`, `VectorInsertOpConvert`, and related slice/shuffle/interleave/deinterleave classes map structural vector operations to SPIR-V composites, shuffles, dynamic extract/insert, or scalar passthroughs.
- `VectorReductionPattern` and `VectorReductionFloatMinMax` lower generic reductions by extracting all elements and combining them with SPIR-V arithmetic/logical operations.
- `VectorReductionToIntDotProd` and `VectorReductionToFPDotProd` recognize reduction forms that can become SPIR-V dot-product operations.
- `VectorLoadOpConverter` and `VectorStoreOpConverter` lower `vector.load` and `vector.store` through SPIR-V element pointers, pointer bitcasts, and memory access attributes.
- `sanitizeDynamicIndex` protects dynamic vector insert/extract from Vector dialect poison index semantics that SPIR-V does not model directly.

## Control Flow

Pattern application is driven externally by dialect conversion. Each pattern first asks the type converter for the converted result type and fails if SPIR-V cannot represent it. Scalarized single-element vectors are commonly handled as passthrough or scalar composite operations.

Composite-like Vector ops become `spirv.CompositeConstructOp`, `spirv.CompositeExtractOp`, or `spirv.CompositeInsertOp` when static indices are known. Dynamic insert/extract use `spirv.VectorInsertDynamicOp` and `spirv.VectorExtractDynamicOp` after index sanitization. Strided slices only support stride 1, using extract/insert for scalar cases or `spirv.VectorShuffleOp` for vector cases.

Reductions either use SPIR-V boolean reductions (`AnyOp`, `AllOp`), generic extracted-element folds, floating min/max extension ops, or specialized dot-product rewrites. Integer dot-product recognition looks for `vector.reduction add` over `arith.muli` of signed/unsigned extensions from i8 vectors and maps to signed, unsigned, or mixed signedness SPIR-V dot operations. Floating dot-product lowering uses `spirv.DotOp`, or a vector of ones when the reduction is a sum rather than a multiply-add.

Vector load/store lowering requires the memref memory space to be a `spirv.storage_class`. It computes an access chain with `spirv::getElementPtr`, optionally bitcasts to a vector pointer, and preserves alignment through SPIR-V memory access attributes.

## Dependencies

The file depends on Arith, SPIR-V IR/types/conversion utilities, Vector IR, static value utilities, MLIR dialect conversion, and LLVM ADT helpers. It assumes `SPIRVTypeConverter` handles legality decisions such as scalarizing single-element vectors and rejecting unsupported vector shapes.

## Integration Points

- `ConvertVectorToSPIRVPass` uses `populateVectorToSPIRVPatterns`.
- Other pipelines can call `populateVectorReductionToSPIRVDotProductPatterns` as a pre-pass or targeted canonicalization before full SPIR-V conversion.
- The load/store patterns integrate with SPIR-V memref lowering by relying on `spirv::getElementPtr`.
- UB poison from folded vector extract/insert cases is handled in the pass by pairing these patterns with UB-to-SPIR-V conversion.

## Risks

- Many patterns intentionally support only 1-D vectors after type conversion; multi-dimensional vectors must be lowered earlier.
- Shape casts for size greater than one generally fail unless the converted type matches the source, so unsupported shape-cast forms must be cleaned up before this conversion.
- Dynamic poison index sanitization changes poison to an arbitrary safe lane or zero lane, which is necessary for SPIR-V but semantically delicate.
- Generic reductions expand to per-element extraction and can produce large code for wide vectors.
- Dot-product rewrites depend on exact producer shapes and extension operations; small canonicalization differences can prevent the optimized lowering.
- Load/store conversion requires SPIR-V storage class memory spaces and valid alignments that fit i32.

## Test/build signals

Tests should cover scalarized size-1 vectors, composite construction/extraction, dynamic extract/insert poison handling, shuffles and strided slices, boolean and arithmetic reductions, integer and floating dot-product rewrites, and vector load/store alignment and storage-class behavior. Build signals include successful linkage with SPIR-V conversion utilities and generated SPIR-V op declarations.
