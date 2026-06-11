# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCReduceCRLogicals.cpp

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCReduceCRLogicals.cpp`
- Purpose: `MachineFunctionPass` that reduces expensive CR-bit logical operations, mainly by restructuring control flow around binary CR ops.
- Key symbols: `PPCReduceCRLogicals`; helper struct `CRLogicalOpInfo`; `splitMBB()`, `updatePHIs()`, `addIncomingValuesToPHIs()`, `computeBranchTargetAndInversion()`.
- Core algorithm: Collect CR logicals, classify them by arity/use shape, trace through one level of `COPY`, and for eligible single-use binary ops feeding branches, move defs near the branch and split the block so the branch can test an input CR bit directly.
- Supported split opcodes: `CROR`, `CRAND`, `CRNOR`, `CRNAND`, `CRORC`, `CRANDC`. Other logicals are recognized for stats/analysis but not block-split transformed.
- Dependencies: `MachineRegisterInfo`, `MachineBranchProbabilityInfo`, `MachineDominatorTree`, `PPCInstrInfo`, SSA machine form, successor/PHI maintenance, and PPC branch opcodes `BC/BCn/BCLR/BCLRn`.
- Integration role: Control-flow canonicalization for PPC CR usage; it trades extra blocks/branches for lower CR-logical latency on targets where CR ops are bottlenecks.
- Risks/study notes: The pass assumes SSA and exactly two successors when splitting. `lookThroughCRCopy()` only handles a common single-copy shape, not general copy chains. PHI updates are manually maintained and therefore easy to break if split logic changes.
