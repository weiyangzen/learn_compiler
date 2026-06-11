# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvtnt_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvtnt_z.s`
Positive encoding coverage for `bfcvtnt z?.h, p?/z, z?.s`. Important visible configuration is the dual `+sve2p2`/`+sme2p2` acceptance and the use of `llvm-objdump --mattr=-sme2` for unknown decoding; this protects the non-top-half BF16 narrowing opcode and printer.
