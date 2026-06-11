# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVMoveMerger.cpp

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMoveMerger.cpp`
- Purpose: post-RA peephole pass merging eligible move pairs into `Zcmp`/`Xqccmp` combined moves or into paired GPR-copy idioms for RV32 `Zdinx`/`P`.
- Important symbols: candidate tests `isCandidateToMergeMVA01S`, `isCandidateToMergeMVSA01`, `isGPRPairCopyCandidateEven/Odd`; search/merge routines `findMatchingInst`, `findMatchingInstPair`, `mergePairedInsns`, `mergeGPRPairInsns`, `mergeMoveSARegPair`.
- Dependencies/config: requires subtarget support for `Zcmp`, vendor `Xqccmp`, or RV32 paired-copy support (`Zdinx` or `P`); uses `RISCVInstrInfo::isCopyInstrImpl`, `LiveRegUnits`, and register-pair/subreg queries from `TargetRegisterInfo`.
- Integration role: compressibility/idiom formation pass that replaces adjacent compatible copies with specialized compact instructions after register allocation has fixed physical registers.
- Risks/study notes: the pass is conservative about intervening defs/uses and may stop early once a conflicting copy is seen; paired-copy opcode selection differs by extension (`FSGNJ_D_IN32X` for `Zdinx`, `PADD_DW` for `P`), so semantics come from target-specific “copy via pair” instructions rather than generic moves.
