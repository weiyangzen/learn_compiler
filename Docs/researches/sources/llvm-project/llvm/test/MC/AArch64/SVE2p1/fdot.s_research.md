# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fdot.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fdot.s`
Positive encoding/feature test for `fdot` in vector and indexed-lane forms, plus legal `movprfx`. It requires `+sve2p1` or `+sme2` and checks bytes, disassembly, unknown decoding, and round-trip stability.

Integration role: exact-byte coverage for FP dot-product instructions. Study note: the file clearly separates whole-vector and lane-selected encodings under one mnemonic.
