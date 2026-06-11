# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfminnm.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfminnm.s`
Positive encoding coverage for `ldfminnm` and `ldbfminnm`, including all ordering suffixes and legal widths. Integration role is regression protection for a large cluster of near-identical opcodes where a single bit distinguishes `min`, `max`, `minnm`, and `maxnm`. Study note: the file is useful for comparing opcode-field progression across the LSFE family.
