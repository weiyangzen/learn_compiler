# Research: sources/llvm-project/llvm/lib/Target/Sparc/LeonPasses.cpp

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/LeonPasses.cpp`
- Purpose: LEON-specific machine passes implementing errata workarounds and diagnostics by inserting `NOP`s or reporting problematic code sequences.
- Important symbols: `ErrataWorkaround` with `checkSeqTN0009A/B`, `checkSeqTN0010`, `checkSeqTN0012`, `checkSeqTN0013`; `InsertNOPLoad`; `DetectRoundChange`; `FixAllFDIVSQRT`.
- Dependencies/integration: uses `SparcSubtarget` feature bits, `TargetInstrInfo`, `TargetRegisterInfo`, and SP opcode knowledge. `INITIALIZE_PASS` registers `ErrataWorkaround`.
- Risks: pattern matching often walks across fallthrough blocks only, not arbitrary CFG edges; transformations mutate code while iterating; `DetectRoundChange` only prints to `errs()` and does not hard-fail compilation; `FixAllFDIVSQRT` inserts large blocks of `NOP`s.
- Study notes: this is the concrete execution side of `LeonFeatures.td`; good place to see how hardware errata are modeled as late machine-code rewrites.
