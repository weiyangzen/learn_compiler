# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/AllReduceLowering.cpp

## Purpose

`AllReduceLowering.cpp` implements an in-dialect rewrite that lowers uniform `gpu.all_reduce` operations inside `gpu.func` bodies to simpler GPU, control-flow, arithmetic, shuffle, barrier, and workgroup-memory operations.

## Important APIs/data structures

- `GpuAllReduceRewriter` owns the lowering of one `gpu::AllReduceOp`.
- `AccumulatorFactory` creates either cloned custom reduction-region bodies or built-in arithmetic/vector reduction operations from `gpu::AllReduceOperation`.
- Helper methods include `createSubgroupReduce`, `createWorkgroupBuffer`, `createIf`, `createPredicatedBlock`, `getDimOp`, and `getDivideBySubgroupSize`.
- `GpuAllReduceRewrite` is a `RewritePattern` targeting `gpu::GPUFuncOp`.
- `populateGpuAllReducePatterns(RewritePatternSet &)` registers the pattern.

## Control Flow

The pattern scans a `gpu.func` for `gpu.all_reduce` ops and rejects the function if any are non-uniform. For each reduction, it computes a linear invocation index and workgroup size from block dimensions and thread IDs. It reduces within each subgroup using XOR `gpu.shuffle` operations, has the first lane of each subgroup write a partial result into a workgroup memory attribution, synchronizes, lets the first active subgroup reduce the partials, stores the final result at index zero, synchronizes again, loads the final result, and replaces the original all-reduce. Custom reduction bodies are cloned into split control-flow blocks and `gpu.yield` is replaced by `cf.br`.

## Dependencies

The file depends on `arith`, `cf`, GPU IR/transforms, `memref`, `vector` reduction helpers, builders, IR mapping, and pattern rewriting.

## Integration Points

This pattern is populated by GPU transform/pass infrastructure to lower higher-level GPU reductions before target-specific conversion. It adds workgroup attributions to the parent `gpu.func`, emits `gpu.barrier` and `gpu.shuffle`, and relies on later lowering to map those ops to target-specific primitives.

## Risks

Only uniform reductions are supported. The subgroup size is fixed at `32`, which is a target assumption and may not match all backends. Workgroup memory allocation uses a fixed `{32}` memref and an unknown location. The lowering introduces explicit control flow and barriers, so incorrect active-width or predicate logic can cause races or invalid loads. Cloning custom reduction regions assumes a two-argument body with `gpu.yield` semantics verified elsewhere.

## Test/build signals

Build signals are successful compilation with arith, cf, memref, vector, and GPU dependencies. Test signals include pattern tests for built-in and custom all-reduce operations, rejection of non-uniform reductions, correct workgroup attribution creation, expected shuffle/barrier/control-flow structure, and later target lowering of emitted GPU primitives.

