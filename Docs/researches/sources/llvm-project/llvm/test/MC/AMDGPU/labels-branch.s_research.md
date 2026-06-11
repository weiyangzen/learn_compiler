# Research: sources/llvm-project/llvm/test/MC/AMDGPU/labels-branch.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/labels-branch.s`
- Purpose: positive branch-label test on VI (`fiji`) for plain `s_branch`.
- Important symbols/config: backward branch to `loop_start`, forward branch to `loop_end`, and label named `gds` to prove keyword-like identifiers remain legal label targets.
- Dependencies: branch fixups and disassembler output.
- Integration role: baseline label resolution test for ordinary branch encoding plus reserved-word-ish labels.
- Risks/study notes: the `gds` case is the non-obvious part; it guards parser ambiguity between identifier labels and special operands.
