# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineScheduler.cpp

Source group: `group-006594-f50b421fe310`
Grouped report: `Docs/researches/groups/group-006594-f50b421fe310_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineScheduler.cpp`
Purpose: SystemZ-specific machine scheduler strategies for both pre-RA and post-RA scheduling.

Important symbols/configuration:
- Pre-RA: `SystemZPreRASchedStrategy : GenericScheduler`
  - `initializeLatencyReduction()` detects long def-use chains and toggles latency scheduling heuristics based on region shape.
  - `definesCmp0Src()` tracks compare-with-zero source register lifetime to help compare elimination.
  - `tryCandidate()` customizes bottom-up candidate choice with physreg bias, latency reduction, weak-edge preference, compare-zero preservation, then original order.
  - `initPolicy()` forces `OnlyBottomUp = true` and conditionally enables pressure tracking only for self-loop regions with enough instructions.
  - `schedNode()` maintains `Cmp0SrcReg` state based on scheduled instructions and CC clobbers.
- Post-RA: `SystemZPostRASchedStrategy : MachineSchedStrategy`
  - Maintains per-MBB `SystemZHazardRecognizer` state in `SchedStates`.
  - `enterMBB()` optionally seeds hazard state from a single predecessor or loop latch/header relationship.
  - `advanceTo()` feeds already-fixed instructions into the recognizer.
  - `pickNode()` chooses from `Available` using grouping cost, resource cost, height, then original order.
  - `releaseTopNode()` marks high-priority SUs that affect decoder grouping or use unbuffered resources.

Dependencies/integration role:
- Pre-RA relies on generic scheduler infra plus `SystemZInstrInfo` compare-zero queries.
- Post-RA is tightly coupled to `SystemZHazardRecognizer`, `TargetSchedModel`, and `MachineLoopInfo`.
- Cross-basic-block hazard-state transfer is notable: it tries to model decoder/resource state beyond one scheduled region.

Risks:
- Heuristics are intentionally architecture-tuned and somewhat opaque; small changes can shift code quality non-locally.
- Pre-RA compare-zero tracking assumes specific CC-def/use patterns; adding new compare-like ops requires updating `SystemZInstrInfo` helpers, not this file alone.
- Post-RA state inheritance from a single predecessor is optimistic; correctness is preserved because it is only heuristic state, but profitability may vary with CFG shape.
- Manual `new`/`delete` management of hazard recognizers is simple but easy to regress if ownership changes.

Study notes:
- Read with the header and hazard recognizer implementation to understand the cost model.
- Pre-RA logic is about dependency shaping; post-RA logic is about decode/resource scheduling and block-to-block continuity.
