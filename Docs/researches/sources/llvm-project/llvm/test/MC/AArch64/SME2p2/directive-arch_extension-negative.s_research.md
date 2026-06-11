# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-arch_extension-negative.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-arch_extension-negative.s`
- Purpose: negative test for `.arch_extension` enable/disable sequencing.
- Key coverage: `sme2p2`, `sme-tmop`, and `sme-mop4` are explicitly turned on then off, and use must fail afterward.
- Integration role: validates extension-state mutation separate from `.arch` and `.cpu`.
- Risks/study notes: this is mainly parser state coverage; instruction choice is incidental.
