# Research: sources/rust/compiler/rustc_mir_transform/src/multiple_return_terminators.rs

## Purpose
This optional optimization replaces jumps to empty return-only blocks with direct `Return` terminators. It removes indirection around function exits when MIR optimization level is high enough.

## Important APIs/Data Structures
The pass is `MultipleReturnTerminators`. It uses `DenseBitSet<BasicBlock>` to track simple return blocks and `TerminatorKind::{Goto, Return}` to rewrite control flow.

## Control Flow
`run_pass` first scans all blocks and marks blocks with no statements and `Return` terminators. It then scans every block again; a `Goto` whose target is one of those simple return blocks is rewritten to `Return`. Finally it calls `simplify::remove_dead_blocks` to remove now-unreachable return blocks.

## Dependencies
The file depends only on MIR core types, `DenseBitSet`, `TyCtxt`, and `crate::simplify`.

## Integration Points
The pass fits late in optimized runtime MIR where replacing a `Goto` with `Return` is semantically safe and can expose dead-block cleanup. It is enabled only at `mir_opt_level >= 4`.

## Risks
The transformation assumes the target block is truly empty; if future MIR adds observable metadata outside statements/terminators, the eligibility check must be revisited. It also changes block structure, so follow-up dead-block removal is required.

## Test/Build Signals
Useful tests inspect optimized MIR for direct returns at opt level 4 and verify no behavior changes for functions with multiple exit paths. Build signals include MIR validation and CFG consistency after dead-block removal.
