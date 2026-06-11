# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmul.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmul.s`
Positive encoding coverage for `bfmul` in indexed-lane, predicated vector, and unpredicated vector forms. It uses both `+sve2,+sve-b16b16` and `+sme2,+sve-b16b16` matrices and checks round-trip disassembly.

Integration role: broad MC coverage for one of the richer BF16 mnemonics. Study note: this file is useful for seeing the three BF16 multiply syntax families in one place.
