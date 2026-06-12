# Research: sources/rust/compiler/rustc_mir_transform/src/ctfe_limit.rs

## Purpose

`ctfe_limit.rs` inserts `ConstEvalCounter` statements into MIR blocks that can consume compile-time evaluation budget: blocks ending in calls/tail calls and blocks with back edges. This supports CTFE loop/call limiting.

## Important APIs and Data Structures

- `CtfeLimit` implements `crate::MirPass`.
- `run_pass()` computes candidate blocks and appends `StatementKind::ConstEvalCounter`.
- `has_back_edge(doms, node, node_data)` detects loop back edges using dominators.

## Control Flow

The pass computes dominators for the MIR CFG, collects all blocks whose terminator is `Call` or `TailCall` or whose successors include a dominator of the current block, then mutates the body preserving CFG and appends a const-eval counter statement to each selected block. It uses the block terminator's source info for the inserted statement.

## Dependencies

The file depends on MIR `Body`, `BasicBlock`, `BasicBlockData`, `Statement`, `StatementKind`, `TerminatorKind`, dominator analysis, `TyCtxt`, and tracing instrumentation.

## Integration Points

The pass is required and runs in the MIR transform pipeline before CTFE needs to enforce operation limits. `from_mir.rs` explicitly ignores `StatementKind::ConstEvalCounter` for coverage spans, so CTFE counters do not pollute coverage mapping.

## Risks

Back-edge detection relies on dominator reachability and successor relationships; unreachable blocks are ignored. Adding counters to all calls and tail calls may affect CTFE accounting granularity, while missing a loop edge could permit unbounded evaluation. The pass preserves CFG and only appends statements, so later passes must tolerate the extra statement kind.

## Test and Build Signals

Tests should cover loops, unreachable loops, calls, tail calls, and straight-line no-call blocks. MIR dumps should show `ConstEvalCounter` appended before relevant terminators. CTFE tests for infinite loops or recursive/call-heavy evaluation should fail at expected limits rather than hanging.
