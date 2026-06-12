# Research: sources/llvm-project/mlir/lib/Dialect/X86/IR/X86Dialect.cpp

## Purpose
This file implements X86 dialect initialization, custom verification, intrinsic operand lowering hooks, and AMX tile type parsing/printing. It connects generated X86 operations and types to LLVM intrinsic conversion support.

## Important APIs/data structures
- `x86::X86Dialect::initialize()` registers generated X86 types and operations.
- `x86::avx512::MaskCompressOp` verifies mutually exclusive `src`/`constant_src` and builds intrinsic operands with a source/default zero value.
- AVX ops such as `DotOp`, `BcstToPackedF32Op`, and packed conversion ops implement `getIntrinsicOperands`.
- AMX helpers include `verifyTileSize`, `verifyMultShape`, `getTileSizes`, `computeStrideInBytes`, and `inferStride`.
- AMX ops `TileZeroOp`, `TileLoadOp`, `TileStoreOp`, `TileMulFOp`, and `TileMulIOp` verify hardware tile constraints and prepare LLVM intrinsic operands.
- `x86::amx::TileType::parse/print` define textual syntax for tile types.

## Control Flow
Dialect initialization includes generated interface/dialect/type/op lists. Intrinsic operand builders adapt already-converted operands, synthesize LLVM constants, compute memref buffer pointers, derive tile row/byte-width values, and emit stride values. AMX transfer verification checks index count, tile size legality, rank/unit-stride assumptions when no explicit stride exists, and multiply shape/type legality. Tile type parsing reads a dimension list and element type between angle brackets, then creates a checked AMX tile type.

## Dependencies
The file depends on X86 dialect headers, LLVM common conversion patterns and descriptors, LLVM dialect/types, MLIR builders/dialect/type utilities, and generated X86 TableGen includes.

## Integration Points
`LegalizeForLLVMExport.cpp` calls each op's `X86IntrinsicOp` interface to rewrite X86 ops to LLVM intrinsics. AMX tile types are converted to `LLVMX86AMXType` by the export legalization. Transform and lowering passes depend on the verifier guarantees encoded here.

## Risks
AMX constraints are hardware-specific: row limits, byte-aligned column widths, and operand shape scaling for BF16/F16/F8/I8 must stay synchronized with LLVM intrinsic semantics. Stride inference assumes valid memref layouts and unit innermost stride unless explicit stride is supplied. Intrinsic operand order is positional and fragile. Tile type parsing must reject invalid shapes through checked construction.

## Test/build signals
Build validates generated X86 includes and LLVM conversion dependencies. Tests should cover AMX tile parse/print, tile load/store stride modes, invalid tile sizes and multiply shapes, AVX512 mask-compress operand variants, and LLVM export conversion to intrinsic calls.
