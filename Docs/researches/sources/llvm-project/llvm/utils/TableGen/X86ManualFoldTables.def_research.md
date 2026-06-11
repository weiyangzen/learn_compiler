# Research: sources/llvm-project/llvm/utils/TableGen/X86ManualFoldTables.def

Source group: `group-007284-803a15dca8ef`
Grouped report: `Docs/researches/groups/group-007284-803a15dca8ef_research.md`

## `sources/llvm-project/llvm/utils/TableGen/X86ManualFoldTables.def`
Purpose: macro-driven data file supplying manual fold-table exclusions, manual register↔memory mappings with flags, and masked-fold safety blocklists. Important symbols/config: `NOFOLD`, `ENTRY`, `NOFOLD_SAME_MASK_PREFIX`, and `NOFOLD_SAME_MASK`; the flags referenced (`TB_*`) come from folding utilities, while consumers are the X86 fold-table emitter sets/maps. Integration/risk/study notes: this is policy data, not code, but it materially changes generated folding legality; comments document why many entries are excluded (alignment, masking, faults, encoding mismatch), so this file is the first place to inspect when fold coverage looks intentionally missing.
