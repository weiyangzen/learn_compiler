# Research: sources/llvm-project/mlir/lib/Conversion/VectorToAMX/VectorToAMX.cpp

## Purpose

This file implements the Vector-to-AMX conversion for MLIR. Its concrete lowering target is the X86 AMX dialect, and the only populated conversion pattern rewrites suitable `vector.contraction` operations into AMX tile loads, AMX tile multiply operations, and AMX tile stores.

The supported contraction shape is intentionally narrow: a 2-D accumulator/result tile with 3-D VNNI-packed left and right inputs. The pass recognizes integer 8-bit input accumulation into i32 and f16/bf16 input accumulation into f32.

## Important APIs/data structures

- `verifyAmxShape(VectorType)`: validates AMX tile limits, including maximum 16 rows and 64 bytes per row, with special handling for VNNI-packed 3-D vectors.
- `isAmxVnniLayout(...)`: validates that a `vector::ContractionOp` has compatible VNNI indexing maps, two reduction dimensions, one M dimension, one N dimension, and non-transposed row-major AMX-friendly layout.
- `validateOperands(...)`: checks accumulator/vector element-type combinations and delegates shape/layout validation.
- `collapseLastDim(...)`: creates `memref.collapse_shape` to fold the packed VNNI dimension into the previous dimension.
- `loadStoreFromTransfer(...)`: opportunistically turns compatible `vector.transfer_read` or `vector.transfer_write` operations into direct AMX tile load/store operations.
- `loadTile(...)` and `storeTile(...)`: bridge between vector values and AMX tile values, either through direct transfer folding or a temporary stack memref.
- `ContractionToAMX`: the main `OpRewritePattern<vector::ContractionOp>`.
- `ConvertVectorToAMXPass`: pass wrapper generated from `GEN_PASS_DEF_CONVERTVECTORTOAMX`.

## Control Flow

`populateVectorToAMXConversionPatterns` registers `ContractionToAMX`. The pass creates a `RewritePatternSet`, populates it, and applies it greedily to the operation.

For each contraction, `ContractionToAMX` first rejects non-ADD combining kinds, unsupported element combinations, invalid AMX tile shapes, and indexing maps that do not describe the expected VNNI-packed matmul. It then lowers the left, right, and accumulator vector values into AMX tiles.

Tile loading first attempts a direct path from a defining `vector.transfer_read`: the code validates in-bounds access, minor-identity maps, memref rank, static contiguous trailing dimensions, and sufficient row length. If that fails, it allocates a temporary memref, writes the vector into it, optionally collapses the packed dimension, and loads an AMX tile from the temporary buffer.

After loading operands, the pattern emits `x86::amx::TileMulFOp` for floating-point accumulation or `x86::amx::TileMulIOp` for integer accumulation. If the result has a single `vector.transfer_write` use, the conversion attempts to replace that write with a direct AMX tile store and erase both vector operations. Otherwise, it stores the tile through a temporary buffer and reads the result back as a vector.

## Dependencies

The file depends on Vector, X86 AMX, MemRef, Arith, Affine, SCF, Linalg interfaces, structured op utilities, pass generation, and greedy pattern rewriting. The Linalg dependency is used for `inferContractionDims`; MemRef and Arith build temporary buffers, subviews, collapse-shape operations, and zero indices.

## Integration Points

- Public entry point: `mlir::populateVectorToAMXConversionPatterns`.
- Pass entry point: generated `ConvertVectorToAMXPass` via `GEN_PASS_DEF_CONVERTVECTORTOAMX`.
- The conversion expects earlier vector/linalg transformations to have formed the AMX-compatible VNNI-packed contraction and compatible transfer operations.
- It integrates with X86 AMX dialect operations: `TileLoadOp`, `TileStoreOp`, `TileMulFOp`, and `TileMulIOp`.

## Risks

- The layout matcher is conservative. Valid computations with transposed, broadcast, masked, dynamic, or non-minor-identity transfer forms will not lower here.
- Direct transfer folding assumes trailing memref dimensions are contiguous and statically large enough; otherwise the fallback stack buffer path is used, which can add memory traffic.
- VNNI packing is inferred from 3-D vector rank and element bit width. Incorrect prior packing or indexing maps will cause match failure.
- The result-store fast path only handles a single direct `vector.transfer_write` use. Other result uses force a tile-to-vector round trip.

## Test/build signals

Build coverage should include the VectorToAMX conversion target and generated conversion pass declarations. Useful tests should check successful lowering for i8xi8-to-i32 and f16/bf16-to-f32 VNNI contractions, direct transfer load/store folding, fallback temporary-buffer lowering, and rejection of invalid shapes, element types, maps, and out-of-bounds transfers.
