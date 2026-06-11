# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-hbc.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-hbc.s`
Branch-consistency feature test for `bc.<cond> label`. It checks all condition-code spellings, relocation kind `fixup_aarch64_pcrel_branch19`, and that the instruction requires `hbc` when the feature is absent. Study note: this is mostly about branch mnemonic acceptance and fixup selection, not raw immediate resolution.
