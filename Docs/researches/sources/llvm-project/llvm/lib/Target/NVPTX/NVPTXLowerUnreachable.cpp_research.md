# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerUnreachable.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerUnreachable.cpp`
Purpose: works around PTX/`ptxas` CFG issues by inserting inline `exit;` before `unreachable` when `unreachable` will not already lower to `trap`.

Key symbols/configuration: `NVPTXLowerUnreachable`, constructor flags `TrapUnreachable` and `NoTrapAfterNoreturn`, `isLoweredToTrap`, inline asm `exit;`.

Dependencies/integration: mirrors `SelectionDAGBuilder::visitUnreachable()` logic, uses target options propagated from `NVPTXTargetMachine.cpp`, and is conditionally added only when `NVPTXSubtarget::hasPTXASUnreachableBug()` is true.

Risks: correctness depends on staying in sync with SelectionDAG unreachable lowering rules. It inserts inline asm calls, so any future PTX terminator modeling changes would need matching updates.

Study notes: this is a backend bug workaround, not a semantic transform. The long comment explains the divergent-CFG hazard it prevents.
