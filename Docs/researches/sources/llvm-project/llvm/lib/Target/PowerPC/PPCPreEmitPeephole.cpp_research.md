# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCPreEmitPeephole.cpp

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCPreEmitPeephole.cpp`
- Purpose: Late `MachineFunctionPass` that performs post-RA / pre-emit cleanups and target-specific peepholes after block placement and other late passes.
- Key symbols/config: `PPCPreEmitPeephole`; stats such as `NumRRConvertedInPreEmit`; CLI flags `ppc-pcrel-linker-opt`, `ppc-late-peephole`, `ppc-set-dscr`.
- Important transforms: `removeRedundantLIs()` deletes repeated `LI/LIS`-style defs while repairing kill/dead flags; `addLinkerOpt()` tags GOT-indirect PC-relative def/use pairs with temporary symbols and implicit def/use barriers; `removeAccPrimeUnprime()` removes dead `XXMTACC`/`XXMFACC` pairs; main loop also removes `UNENCODED_NOP`, self-copies, converts reg+reg ops to immediate form, folds frame offsets, and removes compares when record forms can feed users.
- Branch simplification: Rewrites `BC`/`BCn` fed by `CRSET`/`CRUNSET`, potentially deleting the branch, making it unconditional, and dropping the CR producer if no longer live in successors.
- Dependencies: `PPCInstrInfo`, `PPCSubtarget`, `TargetRegisterInfo`, `RegisterScavenging`, `MCContext`, machine CFG/successor mutation APIs, and `getCRFromCRBit()` from register info headers.
- Integration role: Final machine IR polish before emission; it also injects a DSCR setup sequence into externally linked `main` when requested.
- Risks/study notes: This code is very kill/dead-flag sensitive and mutates CFG/instruction lists in place. The linker-opt path depends on exact operand positions (`operand(2)` for PC-relative memops), so opcode/operand format changes are fragile. The DSCR insertion scavenges a free GPR only in `main`; failure degrades to a warning.
