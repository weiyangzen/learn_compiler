# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/InstSimplifyPass.cpp

Source group: `group-006674-a83a1ae2982a`
Grouped report: `Docs/researches/groups/group-006674-a83a1ae2982a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/InstSimplifyPass.cpp`

- **Purpose:** Iteratively applies `simplifyInstruction()` and dead-instruction deletion across a function until no newly exposed simplifications remain.
- **Important symbols/configuration:** `runImpl()` is the real pass logic. It keeps two work sets (`S1`, `S2`) so only users of recently simplified instructions are revisited after the first full sweep. `NumSimplified` counts successful simplifications.
- **Key implementation pieces:**
  - Skips unreachable basic blocks using the dominator tree because unreachable IR can be malformed for simplification assumptions.
  - Deletes trivially dead instructions eagerly and also after simplification/RAUW if an instruction becomes dead.
  - Uses `WeakTrackingVH` for per-block dead lists before calling `RecursivelyDeleteTriviallyDeadInstructions`.
- **Dependencies/integration:** Needs `SimplifyQuery` populated with `DataLayout`, `TargetLibraryInfo`, `DominatorTree`, and `AssumptionCache`. Both legacy and new-PM adapters preserve CFG only.
- **Risks/constraints:** This is deliberately local simplification, not CFG restructuring. Effectiveness depends on instruction-level simplifiers and may require several rounds. Reachability filtering is important for soundness on weird unreachable IR.
- **Study notes:** This file is mostly a driver around `Analysis/InstructionSimplify.h`; most semantic behavior lives outside this pass.
