# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZElimCompare.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZElimCompare.cpp`
Purpose: post-regalloc compare optimization pass that removes redundant compares and fuses compares with branches/returns/traps/sibcalls. Important symbols: `optimizeCompareZero`, `convertToBRCT`, `convertToLoadAndTrap`, `convertToLoadAndTest`, `convertToLogical`, `adjustCCMasksForInstr`, and `fuseCompareOperations`; `Reference` tracks register use/def overlap; statistics count transformations. Dependencies/integration: depends on `SystemZInstrInfo` condition-code metadata (`TSFlags`, `SystemZII::*` helpers), `LiveRegUnits`, and architectural masks from `SystemZ.h`. Risks/study notes: correctness hinges on precise CC semantics, FP-exception movement checks, and operand liveness scanning; this is a classic high-value miscompile surface.
