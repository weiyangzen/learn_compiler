# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/VectorEmulateMaskedLoadStore.cpp

## Purpose

`VectorEmulateMaskedLoadStore.cpp` lowers `vector.maskedload` and `vector.maskedstore` to scalar control flow over ordinary `memref.load` and `memref.store`. It provides a target-independent fallback for backends that do not directly support masked vector memory operations.

## Important APIs/data structures

- Public entry point: `mlir::vector::populateVectorMaskedLoadStoreEmulationPatterns(RewritePatternSet &, PatternBenefit)`.
- Rewrite patterns: `VectorMaskedLoadOpConverter` and `VectorMaskedStoreOpConverter`.
- Input ops: `vector::MaskedLoadOp` and `vector::MaskedStoreOp`.
- Generated ops: `vector.extract`, `vector.insert`, `scf.if`, `scf.yield`, `memref.load`, `memref.store`, `arith.constant`, and `arith.addi`.
- Alignment is preserved through `llvm::MaybeAlign(maskedOp.getAlignment().value_or(0))`.

## Control Flow

Both converters first require the mask vector to be one-dimensional. The masked load converter initializes the running result with the pass-through vector. For each mask lane, it extracts the mask bit, creates an `scf.if`, loads the current scalar memory element and inserts it into the running vector on the true branch, yields the previous running vector on the false branch, then increments the last memory index. The final running vector replaces the original masked load.

The masked store converter similarly loops over mask lanes. For each true mask bit, it extracts the corresponding scalar from the input vector and stores it to the current memory element inside an `scf.if` with no else branch. After each lane it advances the last index, then erases the original masked store.

## Dependencies

The file depends on MemRef, SCF, Arith, and Vector dialect operations through lowering pattern headers, plus MLIR pattern rewriting. It uses masked operation accessors for base, indices, mask, pass-through or value-to-store operands, vector mask type, and optional alignment.

## Integration Points

The integration surface is `populateVectorMaskedLoadStoreEmulationPatterns`, which adds the two emulation patterns to a caller-owned `RewritePatternSet`. The produced scalar memory and SCF operations let later lowering stages proceed after `vector.maskedload` and `vector.maskedstore` have been eliminated.

## Risks

The lowering only supports one-dimensional masks and increments only the final memory index, so it models contiguous access along the innermost dimension. Multi-dimensional masks or more complex access patterns are rejected. The unrolled `scf.if` sequence can increase IR size linearly with mask length. Correctness depends on preserving pass-through semantics for masked-off load lanes, avoiding stores for masked-off store lanes, and maintaining alignment metadata on scalar memory operations.

## Test/build signals

Build signals include successful compilation with MemRef, SCF, Arith, and Vector dependencies. Test signals should cover masked load pass-through behavior, masked store suppression behavior, index advancement across all lanes, preservation of explicit and absent alignment, replacement/erasure of original masked ops, and match failure for non-1-D mask vectors.
