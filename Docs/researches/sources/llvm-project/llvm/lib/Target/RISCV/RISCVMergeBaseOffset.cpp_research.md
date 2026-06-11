# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVMergeBaseOffset.cpp

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMergeBaseOffset.cpp`
- Purpose: SSA machine pass that folds address-calculation offsets into base-global lowering sequences and, in some cases, directly into memory ops or scaled vendor memory forms.
- Important symbols: pattern detector `detectFoldable`; offset folders `detectAndFoldOffset`, `foldOffset`, `foldLargeOffset`, `foldShiftedOffset`; memory folding helpers `foldIntoMemoryOps`, `foldShxaddIntoScaledMemory`.
- Dependencies/config: handles `LUI`/`AUIPC`/`PseudoMovAddr`/`QC_E_LI` medlow/medany forms, requires SSA, and uses `MachineRegisterInfo` one-use checks heavily; vendor-specific scaled-memory folding requires `Xqcisls` on RV32.
- Integration role: canonical late peephole that shortens global-address sequences and can retarget users from temporary address registers back to the original base-defining instruction.
- Risks/study notes: AUIPC folding is bounded by global object size to avoid moving outside object reach; `foldIntoMemoryOps` requires every use to be a compatible memory use with the same offset, including special handling for inline asm memory constraints and SFB pseudo loads.
