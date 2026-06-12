# Research: sources/llvm-project/polly/lib/CodeGen/Utils.cpp

## Purpose
`Utils.cpp` contains CFG utility code for Polly code generation, chiefly the logic to conditionally execute newly generated SCoP code when a runtime check succeeds and fall back to the original region otherwise.

## Important APIs/data structures
The file defines a local `splitEdge` helper and `polly::executeScopConditionally`. It uses `Scop`, `Region`, `BasicBlock`, `CondBrInst`, `DominatorTree`, `RegionInfo`, `LoopInfo`, and `PollyIRBuilder`.

## Control flow
`splitEdge` always creates a new middle block on a specified edge and updates dominator, loop, and optional region info. `executeScopConditionally` splits the entering edge and exiting edge of a simple SCoP region, creates `polly.start` and `polly.exiting` blocks for new generated code, inserts a branch on the runtime check to either generated code or original entry, connects generated exit to the merge block, and splits the fallback edge to avoid a critical edge.

## Dependencies
It depends on LLVM block splitting utilities and Polly SCoP region metadata. The runtime-check value is usually produced by `IslNodeBuilder::createRTC`.

## Integration points
Code generation uses the returned start/exiting block pair as insertion anchors for generated Polly code. The returned conditional branch can be annotated or inspected by callers.

## Risks
The routine assumes a simple region with entering and exiting blocks. RegionInfo updates are delicate, especially when surrounding regions use the original entry as an exit. Incorrect loop membership or dominator updates can break later LLVM passes.

## Test/build signals
CFG tests should verify fallback and generated paths, no critical edge from the conditional split to original entry, correct RegionInfo/LoopInfo preservation for nested regions, and behavior when the SCoP is inside a loop.
