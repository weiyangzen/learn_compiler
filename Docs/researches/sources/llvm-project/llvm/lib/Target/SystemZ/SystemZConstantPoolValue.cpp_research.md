# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZConstantPoolValue.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZConstantPoolValue.cpp`
Purpose: implementation of SystemZ-specific machine constant-pool entries for TLS-related symbol references. Important symbols: stores `GV` and `Modifier`, deduplicates compatible entries in `getExistingMachineCPValue`, contributes DAG CSE identity via pointer+modifier, and prints as `GV@modifier`. Dependencies/integration: consumed by asm-printer constant-pool emission and earlier SelectionDAG lowering. Risks/study notes: equality only checks symbol, modifier, and sufficient alignment; no extra payload exists today.
