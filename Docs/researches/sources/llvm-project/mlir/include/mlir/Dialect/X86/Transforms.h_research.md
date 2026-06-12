# Research: sources/llvm-project/mlir/include/mlir/Dialect/X86/Transforms.h

## Purpose
This header declares X86 dialect transformation entry points, AVX2 helper lowerings, mask utilities, specialized vector contraction lowerings, transpose lowering options, and LLVM export integration.

## Important APIs/Data Structures
`MaskHelper` packs and unpacks immediate masks for blend, shuffle, and permute operations. Pattern population functions cover vector contract to FMA, packed dot product, BF16 emulated FMA, producer sinking, FMA shuffling, and AMX dot product. `x86::avx2::intrin` and `inline_asm` declare helpers for AVX2 unpack, shuffle, permute, and blend operations. `TransposeLoweringOptions` and `LoweringOptions` configure specialized 4x8 and 8x8 f32 transpose lowering.

## Control Flow
Clients populate rewrite patterns, configure lowering options, or call AVX2 helper builders with an `ImplicitLocOpBuilder`. LLVM export flow is split into pattern population, conversion target configuration, and dialect conversion interface registration.

## Dependencies
The header includes `mlir/IR/Value.h` and forward declares `ImplicitLocOpBuilder`, `LLVMConversionTarget`, `LLVMTypeConverter`, `RewritePatternSet`, and `DialectRegistry`. Helper functions depend on MLIR vector values and LLVM conversion infrastructure.

## Integration Points
Transform descriptor ops from `X86TransformOps.td` map to pattern population functions here. X86 dialect lowering to LLVM uses `populateX86LegalizeForLLVMExportPatterns`, `configureX86LegalizeForExportTarget`, and `registerConvertX86ToLLVMInterface`.

## Risks
Mask bit ordering must match Intel/LLVM intrinsic semantics. Inline assembly helpers can be less portable than intrinsic/shuffle lowerings. Specialized transposes are shape-specific, and incorrect benefit or option selection can lead to invalid or suboptimal rewrites.

## Test/Build Signals
Build requires definitions for all declared helpers and pattern entry points. Tests should cover immediate mask packing/extraction, AVX2 transpose helper behavior, pattern population through transform ops, and LLVM export legality for X86 intrinsic-like ops.
