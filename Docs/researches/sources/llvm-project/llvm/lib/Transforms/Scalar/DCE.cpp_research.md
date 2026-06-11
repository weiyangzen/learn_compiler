# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/DCE.cpp

Source group: `group-006671-47c7effb09c5`
Grouped report: `Docs/researches/groups/group-006671-47c7effb09c5_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/DCE.cpp`
Purpose: straightforward dead code elimination for trivially dead instructions, plus a separate pass for redundant debug-instruction cleanup.

Important symbols/configuration:
- `DCEEliminated` and `DCECounter` provide stats and debug-controlled deletion.
- `DCEInstruction()` is the core primitive: if `isInstructionTriviallyDead()` succeeds, it salvages debug info/knowledge, nulls operands, queues newly-dead operand instructions, and erases the instruction.
- `eliminateDeadCode()` seeds the process by scanning the function once, then drains a `SmallSetVector` worklist for transitive cleanup.
- `RedundantDbgInstEliminationPass::run()` just calls `RemoveRedundantDbgInstrs` per block.

Dependencies:
- Uses `TargetLibraryInfo` in deadness queries.
- Relies on `salvageDebugInfo`, `salvageKnowledge`, `isInstructionTriviallyDead`, and debug-assume utilities from LLVM transforms support.

Integration role:
- `DCEPass` under the new PM preserves CFG analyses only; the legacy `DCELegacyPass` mirrors behavior for old PM.
- This pass is intentionally conservative and local: no CFG rewrites, no speculative analysis, just iterative removal of instructions whose side effects are provably absent.

Risks:
- Effectiveness depends on `isInstructionTriviallyDead`; anything not classified there survives.
- Operand nulling before erase is important for cascading deadness discovery and can be easy to overlook when studying behavior.
- Knowledge/debug salvage must stay aligned with LLVM’s poison/debug semantics to avoid dropping useful metadata.

Study notes:
- This file is small; the key detail is the transitive worklist triggered by operand cleanup, which distinguishes DCE from a one-shot dead-inst sweep.
- If comparing passes, this is the simplest scalar cleanup in the set and often runs after stronger simplifiers expose dead instructions.
