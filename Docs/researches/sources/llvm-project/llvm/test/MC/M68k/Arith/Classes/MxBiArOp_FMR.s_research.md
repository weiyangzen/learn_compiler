# Research: sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxBiArOp_FMR.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxBiArOp_FMR.s`
Covers register-to-memory `add` encodings, again across indexed, displaced, and indirect address modes. Important symbols are the EA forms; study note: this file is a good reference for how source data-register selection changes only the opcode high bits while EA bytes stay structured.
