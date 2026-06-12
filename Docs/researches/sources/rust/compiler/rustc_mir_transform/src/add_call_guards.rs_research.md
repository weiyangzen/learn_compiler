# Research: sources/rust/compiler/rustc_mir_transform/src/add_call_guards.rs

## Purpose
This pass breaks selected outgoing edges from call-like MIR terminators by inserting guard blocks. The main goal is to avoid critical edges from LLVM `invoke`-style calls, where code associated with the normal edge cannot be inserted after the invoke terminator in the same block.

## Important APIs/data structures
`AddCallGuards` is an enum with `AllCallEdges` and `CriticalCallEdges` modes. The pass counts predecessors in an `IndexVec<BasicBlock, u8>`, records work items as `Action::Call` or `Action::Asm { target_index }`, and creates new `BasicBlockData` blocks containing a single `Goto`. `generates_invoke` classifies `UnwindAction` values into LLVM-call versus LLVM-invoke-like lowering.

## Control flow
The pass first counts incoming edges for every successor. It scans all basic blocks for calls whose normal target has more than one predecessor and whose unwind action generates an invoke, or all call edges in the broader mode. In critical-edge mode it also handles `asm!` with outputs and labels or invoke-generating unwinds. For every selected edge it appends a new block and rewrites the terminator target to point to that new guard block, which then jumps to the original destination.

## Dependencies
It depends on MIR terminator APIs, `rustc_index` for indexed vectors, and `tracing` for debug output. It is intentionally CFG-mutating but local: it does not need type context information.

## Integration points
The pass prepares MIR for backend/codegen constraints and for edge-local actions produced by invokes and inline assembly. The module comment notes that later CFG simplification may undo much of this, so the pass is positioned where temporary edge splitting is useful.

## Risks
The predecessor count saturates at `u8`, which is fine for detecting greater-than-one but not exact counts. Inline assembly handling is deliberately narrower than calls and depends on correctly recognizing output operands and label targets. If a later pass expects the split edges to persist, running simplification too early can remove the inserted guard blocks.

## Test/build signals
Validation should check that rewritten targets still preserve cleanup-ness and source info. MIR/codegen tests involving `extern "C-unwind"` calls, invokes, and `asm!` with labels plus outputs should show edge splitting only where needed. A CFG dump before and after simplify is useful for confirming the pass's transient behavior.
