# Research: sources/llvm-project/llvm/test/MC/ARM/vmov-vmvn-illegal-cases.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vmov-vmvn-illegal-cases.s`
Purpose: rejects illegal immediate constants for vector-immediate `vmov`/`vmvn` forms and invalid destination register classes. Important cases include constants that are not representable by NEON immediate encodings. Study note: this complements the positive replicate test below.
