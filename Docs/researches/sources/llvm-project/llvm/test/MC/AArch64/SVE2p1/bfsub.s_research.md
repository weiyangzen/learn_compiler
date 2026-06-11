# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfsub.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfsub.s`
Positive encoding/feature test for `bfsub`, with predicated and unpredicated forms plus legal `movprfx` sequences. Exact bytes and unknown-decoding behavior are checked.

Integration role: BF16 arithmetic opcode regression coverage. Study note: the file demonstrates that predicated and unpredicated forms are distinct encodings, not just syntax aliases.
