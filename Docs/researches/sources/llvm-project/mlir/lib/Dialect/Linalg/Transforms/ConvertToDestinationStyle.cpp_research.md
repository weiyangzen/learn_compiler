# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/ConvertToDestinationStyle.cpp

## Purpose

`ConvertToDestinationStyle.cpp` rewrites non-DPS tensor producers into destination-passing style and provides helper APIs for bufferizing selected tensor-producing ops to explicit allocations. Its DPS rewrites insert destination tensors such as `tensor.empty`, making subsequent empty-tensor elimination and bufferization more effective.

The file handles `tensor.from_elements`, `tensor.generate`, and `tensor.pad` as rewrite patterns. It also contains `linalg::bufferizeToAllocation` overloads for `tensor.pad`, `vector.mask`, `bufferization.alloc_tensor`, and generic `BufferizableOpInterface` operations.

## Important APIs/data structures

- `createInserts()` recursively lowers `tensor.from_elements` into a chain of `tensor.insert` operations over a destination tensor.
- `createMemcpy()` copies a tensor source into a memref destination using one of three configured copy mechanisms: `bufferization.materialize_in_destination`, `memref.copy`, or `linalg.copy`.
- `movePaddingToFillOrGenericOp()` converts the padding region of `tensor.pad` into either `linalg.fill` for constant/invariant padding or a `linalg.generic` for index-dependent padding.
- `reifyOrComputeDynamicSizes()` obtains dynamic tensor sizes by shape reification or `tensor.dim`.
- `createAllocationForTensor()` creates `memref.alloc` or `memref.alloca`, optionally adding a `memref.dealloc`.
- `rewriteInDestinationPassingStyle()` overloads convert `tensor::FromElementsOp`, `tensor::GenerateOp`, and `tensor::PadOp`.
- `bufferizeToAllocation()` overloads allocate buffers and optionally bufferize operations in place.
- `populateConvertToDestinationStylePatterns()` registers the DPS rewrites.

## Control Flow

`tensor.from_elements` is replaced by a `tensor.empty` plus recursively generated `tensor.insert` ops. Scalars are handled as a zero-rank insert.

`tensor.generate` is replaced by a `tensor.empty` whose dynamic extents come from the original op and a parallel identity-map `linalg.generic`. The generate body is merged into the generic body after replacing index block arguments with `linalg.index` operations, and `tensor.yield` becomes `linalg.yield`.

`tensor.pad` first reifies result dynamic sizes. If it has `nofold` and all padding is zero, the rewrite explicitly allocates with `bufferization.alloc_tensor` and emits `linalg.copy`. Otherwise it creates an empty destination, fills or generically computes padding, and inserts the original source into the padded destination with `tensor.insert_slice`.

The allocation helpers create memrefs for tensor results, copy existing tensor contents where needed, and use `bufferization.to_tensor` with `restrict` and `writable` when the new allocation cannot alias other tensors. The generic operation overload finds one out-of-place tensor operand/result alias set, allocates for it, rewrites the operand through `to_tensor`, and optionally invokes the op's `BufferizableOpInterface`.

## Dependencies

- Tensor dialect ops: `FromElementsOp`, `GenerateOp`, `PadOp`, `EmptyOp`, `InsertOp`, `InsertSliceOp`, `DimOp`.
- Linalg ops: `GenericOp`, `FillOp`, `CopyOp`, `YieldOp`, and `IndexOp`.
- Bufferization dialect and interface APIs: `AllocTensorOp`, `ToBufferOp`, `ToTensorOp`, `MaterializeInDestinationOp`, `BufferizableOpInterface`, analysis state, and memref type helpers.
- MemRef ops: `AllocOp`, `AllocaOp`, `DeallocOp`, `SubViewOp`, `CopyOp`.
- Shape reification and static value utilities.
- Arith constants and pattern matching for constant padding values.

## Integration Points

- `populateConvertToDestinationStylePatterns` plugs into Linalg/tensor canonicalization or preprocessing pipelines before bufferization.
- `bufferizeToAllocation` is a utility API for callers that need one operation converted to a fresh allocation rather than relying entirely on whole-function bufferization.
- `movePaddingToFillOrGenericOp` preserves non-core `tensor.pad` attributes on the created fill/generic operations, maintaining metadata for downstream passes.
- The `to_tensor` operations marked `restrict` and `writable` communicate non-aliasing newly allocated buffers to later bufferization passes.

## Risks

- `tensor.from_elements` lowering assumes static shape because it enumerates every element. Large tensors can produce many `tensor.insert` operations.
- `tensor.generate` and `tensor.pad` only support single-block bodies.
- Non-constant or index-dependent pad bodies require region movement into a generic op; mistakes in block argument replacement would change semantics.
- Allocation helpers use default local `BufferizationOptions` and `BufferizationState`, with TODOs noting that options/state may need to be caller-controlled.
- Generic `bufferizeToAllocation(Operation *)` supports only one out-of-place buffer and rejects ops with tensor results that bufferize to allocation.
- Debug-only checks reject nested tensor ops, so release builds depend on callers respecting that unsupported case.

## Test/build signals

- Build signal is inclusion in `MLIRLinalgTransforms` with Tensor, Bufferization, MemRef, Arith, and Linalg link dependencies.
- Positive tests should check `tensor.from_elements`, `tensor.generate`, zero/nonzero `tensor.pad`, constant padding, invariant padding, and index-dependent padding.
- Bufferization helper tests should exercise each memcpy mode and allocation mode, including `emitDealloc`.
- Negative tests should cover multi-block generate/pad regions, unsupported generic bufferization cases, multiple out-of-place operands, unranked tensors, and nested tensor ops.
- IR checks should verify `restrict` and `writable` attributes on `bufferization.to_tensor` for fresh allocations.
