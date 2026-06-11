# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/JumpTableToSwitch.cpp

Source group: `group-006674-a83a1ae2982a`
Grouped report: `Docs/researches/groups/group-006674-a83a1ae2982a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/JumpTableToSwitch.cpp`

- **Purpose:** Detects small constant-function jump tables feeding indirect calls and expands them into explicit `switch`-based direct calls.
- **Important symbols/configuration:** Profitability is controlled by `JumpTableSizeThreshold` and `FunctionSizeThreshold`. `NumEligibleJumpTables` and `NumJumpTablesConverted` track coverage/conversion.
- **Key implementation pieces:**
  - `parseJumpTable()` looks for `load (gep @global_table, index)` where the table is a constant `GlobalVariable`; it uses `collectOffset()` and `ConstantFoldLoadFromConst()` to enumerate target functions and rejects declarations / large callees.
  - `expandToSwitch()` splits the block at the indirect call, creates a default unreachable block, emits one direct-call block per target, and creates a result PHI when the call is non-void.
  - Profile handling is nontrivial: indirect-call VP metadata is translated into switch branch weights using GUID lookup (`AssignGUIDPass` metadata or IRPGO naming helpers), with unknown-weight fallback when needed.
- **Dependencies/integration:** Uses `DomTreeUpdater`, optional cached DT/PDT, `OptimizationRemarkEmitter`, constant folding, profiling utilities, and branch-weight helpers. The pass scans function blocks, transforms matching `CallInst`s, and preserves DT/PDT only if they were available and updated.
- **Risks/constraints:** Matching is intentionally narrow: only simple indirect `CallInst`s, not `musttail`, through simple non-atomic/non-volatile loads from a constant jump table. Profitability is heuristic and based on table/callee size, not a full cost model.
- **Study notes:** The interesting part is metadata preservation: semantic lowering is straightforward, but profile/value-profile remapping is what makes the transform production-quality rather than just a structural rewrite.
