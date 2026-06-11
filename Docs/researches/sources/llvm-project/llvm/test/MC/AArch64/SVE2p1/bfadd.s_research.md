# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfadd.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfadd.s`
Positive encoding coverage for `bfadd` in both predicated and unpredicated forms, including legal `movprfx` fusion patterns. Important configuration: `+sve-b16b16` paired with either `+sve2` or `+sme2`.

Integration role: exact-byte and round-trip coverage for BF16 arithmetic instructions. Risk/study note: the paired `movprfx` examples document allowed instruction adjacency, which is easy to regress in assembler validation.
