# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmaxnm-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmaxnm-diagnostics.s`
Negative diagnostic file for `bfmaxnm`. It checks the same restricted predicate and width rules as `bfmax-diagnostics.s`.

Integration role: parser regression coverage for NaN-min/max variant mnemonics. Study note: most value here is confirming each mnemonic is bound to the right opcode-specific parser entry.
