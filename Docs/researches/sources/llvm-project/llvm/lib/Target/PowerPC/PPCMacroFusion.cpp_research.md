# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCMacroFusion.cpp

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMacroFusion.cpp`
- Purpose: implements PowerPC macro-fusion DAG mutation logic for adjacent instruction pairing during machine scheduling.
- Important symbols:
  - `FusionFeature` models a single fusion rule: support bit, dependent operand index, opcode sets for first/second instructions, and fusion kind enum auto-generated from `.def`.
  - `matchingRegOps`, `matchingImmOps`, `checkOpConstraints`, `shouldScheduleAdjacent`.
  - `createPowerPCMacroFusionDAGMutation()` exports the mutation.
- Dependencies:
  - Pulls feature definitions from `PPCMacroFusion.def` and subtarget feature predicates from `PPCSubtarget`.
  - Uses `createMacroFusionDAGMutation` from generic codegen.
- Integration role: turns declarative opcode-pair specs plus operand constraints into scheduling adjacency preferences, enabling hardware fusion opportunities.
- Risks:
  - Constraint logic is partly hand-coded per fusion kind; bad operand-index assumptions or immediate-sign-extension handling could misclassify pairs.
  - In `shouldScheduleAdjacent`, failing the dependent-register check returns `false` immediately for that feature rather than continuing to other candidate features.
- Study notes:
  - Some fusion kinds require only opcode-class membership; others check exact immediates, CR target register, zero-register exclusions, or SPR numbers for `mtspr` aliases.
  - `FirstMI == nullptr` is used as a cheap “can this be second in a fused pair?” probe.
