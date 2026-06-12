# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/ShuffleRewriter.cpp

## Purpose
Rewrites 64-bit `gpu.shuffle` operations into pairs of 32-bit shuffles, enabling targets whose native shuffle support is limited to 32-bit values.

## Important APIs/data structures
The central pattern is `GpuShuffleRewriter`, registered by `populateGpuShufflePatterns`. It emits `arith::BitcastOp`, `TruncIOp`, `ShRUIOp`, `ExtUIOp`, `ShLIOp`, `OrIOp`, `AndIOp`, and nested `gpu::ShuffleOp`s.

## Control Flow
The pattern matches only 64-bit integer or float values. Floats are bitcast to `i64`, low and high 32-bit halves are extracted, each half is shuffled with the original offset/width/mode, halves are reassembled, floats are bitcast back, and validity results are ANDed.

## Dependencies
Depends on GPU shuffle ops, Arith bit/integer operations, builders, and bounded rewrite recursion support.

## Integration Points
Used as a legalization pattern before lowering GPU shuffles to targets that cannot directly shuffle 64-bit payloads.

## Risks
The pattern creates additional `gpu.shuffle` operations, so bounded recursion is required. It intentionally rejects non-64-bit values and non-int/float types. Correctness depends on preserving bit layout across integer and float bitcasts.

## Test/build signals
Tests should cover `i64`, `f64`, rejection of `i32/f32`, validity combination, recursive rewrite termination, and preservation of mode/offset/width operands.
