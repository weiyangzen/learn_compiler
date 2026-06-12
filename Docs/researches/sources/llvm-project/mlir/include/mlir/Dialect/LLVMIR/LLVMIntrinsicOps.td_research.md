# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/LLVMIntrinsicOps.td

## Purpose
This TableGen file defines MLIR LLVM dialect operations for LLVM intrinsics, all under the `llvm.intr.*` namespace. It covers scalar and vector math intrinsics, memory intrinsics, constrained floating-point calls, overflow and saturation intrinsics, optimization hints, coroutine and debug intrinsics, vector reductions, matrix intrinsics, masked operations, annotations, traps, vector insert/extract/interleave operations, and vector predication intrinsics.

## Important APIs/Data Structures
The file builds most operations from reusable classes: `LLVM_UnaryIntrOpBase`, `LLVM_BinarySameArgsIntrOpBase`, `LLVM_TernarySameArgsIntrOpBase`, `LLVM_CountZerosIntrOp`, `LLVM_PowFI`, `LLVM_MemcpyIntrOpBase`, `LLVM_ConstrainedIntr`, `LLVM_ArithWithOverflowOp`, vector reduction bases, and vector predication bases. These classes specialize `LLVM_OneResultIntrOp`, `LLVM_TwoResultIntrOp`, `LLVM_ZeroResultIntrOp`, or `LLVM_IntrOp` from `LLVMOpBase.td`.

Key data modeled by the ops includes overloaded intrinsic result/operand positions, immediate argument attributes such as `is_zero_poison`, `is_int_min_poison`, `isVolatile`, `len`, `prob`, `failureKind`, rounding mode attributes, FP exception behavior attributes, fastmath flags, access group and alias metadata attributes, op bundle operands, debug metadata attributes, and vector mask/effective-vector-length operands.

## Control Flow
The file first defines generic intrinsic templates, then emits large families of concrete operations. Simple math intrinsics mostly rely on inherited assembly formats and inherited LLVM/MLIR import-export builders. More complex families override builder code: constrained FP ops manually build `llvm::Intrinsic::experimental_constrained_*` declarations and translate rounding/exception attributes; memory intrinsics append metadata and arg/result attributes; debug intrinsics defer import through `moduleImport.addDebugIntrinsic` or manually construct DIBuilder records on export.

The source-level control flow is declarative: TableGen records feed generated op classes, parsers/printers, verifiers, builders, and LLVM IR translation hooks. Runtime control flow appears in embedded C++ snippets that decide whether to create optional passthrough operands, attach metadata, drop untranslatable debug labels/scopes, or map intrinsic arguments and immargs.

## Dependencies
The file includes `mlir/IR/OpBase.td`, LLVM dialect attribute and enum definitions, `LLVMOpBase.td`, `InferTypeOpInterface.td`, and `MemorySlotInterfaces.td`. It depends heavily on type constraints and base intrinsic translation logic defined in `LLVMOpBase.td`. It also references LLVM translation/import helpers such as `moduleTranslation`, `moduleImport`, `llvm::Intrinsic`, `llvm::MatrixBuilder`, `llvm::DIBuilder`, `llvm::ConstantRange`, and vector/type helpers declared by the LLVM dialect support headers.

## Integration Points
The operations integrate with LLVM import/export through `llvmBuilder`, `mlirBuilder`, `llvmArgIndices`, overloaded operand lists, immarg lists, and generated op interfaces. Memory intrinsics implement promotion and safe memory slot interfaces so stack/memory transformations can reason about memcpy, memmove, memset, lifetime, invariant-group, and masked memory operations. Debug intrinsic ops integrate with LLVM debug info translation. Vector, matrix, and VP intrinsics integrate with LLVM's intrinsic declarations and LLVM IRBuilder APIs.

## Risks
The main risk is drift between LLVM intrinsic signatures and the MLIR operation definitions. Immediate-argument positions, overloaded operand indices, and result packing must match LLVM exactly. Metadata-bearing memory intrinsics are sensitive to omitted `baseArgs`, incorrect alias/access-group propagation, and incorrect `llvmArgIndices`. Debug intrinsics intentionally drop some invalid or cyclic metadata cases, so round-tripping may be lossy. Vector insert/extract constraints use bit-width and scalable-vector predicates that must remain consistent with LLVM intrinsic legality.

## Test/Build Signals
TableGen generation should fail if included types, attributes, interfaces, enum names, or builder snippets are inconsistent. Op parser/printer tests should cover custom assembly for memory, constrained FP, debug, matrix, masked, vector, VP, and trap intrinsics. LLVM import/export tests should check intrinsic name mapping, overloaded type resolution, immarg lowering, metadata attachment, op bundle handling, and debug record behavior. Verifier tests are especially relevant for `LLVM_SincosOp`, `LLVM_AssumeOp`, masked gather/scatter, vector insert/extract, and memory intrinsic attributes.
