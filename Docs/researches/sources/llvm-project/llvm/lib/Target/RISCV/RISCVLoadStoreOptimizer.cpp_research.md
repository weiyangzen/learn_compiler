# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVLoadStoreOptimizer.cpp

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVLoadStoreOptimizer.cpp`
- Purpose: combines adjacent loads/stores into vendor/MIPS paired forms and fixes invalid RV32 `Zilsd` pseudo pairs after register allocation.
- Important symbols: top-level `RISCVLoadStoreOpt` pass; pairing path `tryToPairLdStInst`, `findMatchingInsn`, `mergePairedInsns`, `tryConvertToXqcilsmLdStPair`, `tryConvertToXqcilsmMultiLdSt`, `tryConvertToMIPSLdStPair`; repair path `fixInvalidRegPairOp`, `isValidZilsdRegPair`, `splitLdSdIntoTwo`.
- Dependencies/config: requires `NoVRegs`, `AAResultsWrapperPass`, `RISCVInstrInfo::isPairableLdStInstOpc/isLdStSafeToPair`, subtarget feature checks for `useMIPSLoadStorePairs`, `hasVendorXqcilsm`, `hasStdExtZilsd`, and uses `LiveRegUnits` plus alias analysis to prove safe motion/merging.
- Integration role: machine-level peephole/combiner for paired-memory encodings and a post-RA legalization step for RV32 paired pseudos.
- Risks/study notes: Xqcilsm multi-load/store formation only scans top-down and only for simple reg+imm forms; `splitLdSdIntoTwo` preserves symbolic offsets but clones 8-byte memrefs conservatively onto each 4-byte split op, noted by FIXME.
