# Research: sources/llvm-project/llvm/test/MC/ARM/vorr-vbic-illegal-cases.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vorr-vbic-illegal-cases.s`
Purpose: rejects illegal immediate constants for NEON `vorr`/`vbic` immediate forms. Important difference is that `vorr` failures often surface as invalid instruction plus near-miss register-class notes, while `vbic` largely reports invalid operand. Study note: representability rules for NEON logical immediates are stricter than simple bitmask size.
