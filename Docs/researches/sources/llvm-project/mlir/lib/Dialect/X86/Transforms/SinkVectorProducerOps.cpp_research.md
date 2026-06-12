# Research: sources/llvm-project/mlir/lib/Dialect/X86/Transforms/SinkVectorProducerOps.cpp

## Purpose
This file implements rewrite patterns that sink vector producer operations, specifically `vector.transfer_read` and `vector.load`, closer to their first same-block users to reduce live ranges in X86-oriented vector pipelines.

## Important APIs/data structures
- `getSameBlockUsers` collects all result users and fails if any user is in a different block.
- `checkLooping` detects a pathological case where adjacent producers share the same immediate consumer and repeated sinking would loop.
- Template pattern `SinkVectorProducerOps<producerOp>` handles both `vector::TransferReadOp` and `vector::LoadOp`.
- `populateSinkVectorProducerOpsPatterns` registers both producer specializations.

## Control Flow
For a matched producer, the pattern gathers same-block users and rejects looping cases. It scans forward through the block, tracking all vector load/transfer-read producers encountered and recording the first later operation that uses each producer. After the scan, it moves each tracked producer immediately before its first user.

## Dependencies
The file depends on Vector IR, VectorUtils, X86 transforms/dialect headers, built-in attributes, dominance, pattern matching, pass headers, and the greedy rewrite driver. The core mutation uses MLIR operation block/list movement.

## Integration Points
The pattern is available through `x86::populateSinkVectorProducerOpsPatterns` and the X86 transform dialect. It is intended to run before or during X86 vector lowering where shorter live ranges can help downstream scheduling/register pressure.

## Risks
Operation movement must preserve dominance and side-effect semantics. The implementation restricts to same-block users but does not perform a full memory-effect dependence analysis around moving loads, so it relies on the intended pipeline context and producer purity/ordering assumptions. The loop detector is heuristic and includes a suspicious push of the original op while scanning adjacent producers, so regression tests are important.

## Test/build signals
Tests should check sinking of single and multiple vector loads/transfer reads to first users, refusal for cross-block users, prevention of repeated rewrite loops when producers share consumers, and preservation around intervening operations expected by the pipeline. Build validation is through `MLIRX86Transforms`.
