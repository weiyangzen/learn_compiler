# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Pipelines/BufferizationPipelines.cpp

## Purpose
Defines and registers the default buffer deallocation pipeline used after one-shot bufferization.

## Important APIs/data structures
Key APIs are `buildBufferDeallocationPipeline(OpPassManager &)`, `buildBufferDeallocationPipeline(OpPassManager &, const BufferDeallocationPipelineOptions &)`, and `registerBufferizationPipelines`. It uses `BufferDeallocationPipelineOptions` and `OwnershipBasedBufferDeallocationPassOptions`.

## Control Flow
The pipeline expands `memref.realloc` without emitting deallocs, canonicalizes, runs ownership-based buffer deallocation, canonicalizes again, runs buffer deallocation simplification, lowers deallocations, runs CSE, then canonicalizes a final time. Registration exposes the pipeline as `buffer-deallocation-pipeline`.

## Dependencies
Depends on bufferization transform pass factories, memref transform pass factories, `PassManager`, and generic transforms such as canonicalizer and CSE.

## Integration Points
Tools can invoke the named pipeline after bufferization. It wires together lower-level passes into the expected deallocation cleanup sequence and forwards `privateFunctionDynamicOwnership`.

## Risks
The pipeline assumes ordinary deallocation operations are not already present, except `memref.realloc` handling. Pass order is important because simplification expects ownership-based `bufferization.dealloc` IR, and lowering expects simplified deallocation semantics.

## Test/build signals
Build target is `MLIRBufferizationPipelines`. Tests should invoke `--pass-pipeline='builtin.module(buffer-deallocation-pipeline)'` on one-shot-bufferized IR and verify realloc expansion, ownership dealloc insertion, simplification, lowering, CSE, and canonicalization results.
