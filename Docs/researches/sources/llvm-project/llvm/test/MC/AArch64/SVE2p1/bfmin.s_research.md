# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmin.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmin.s`
Positive encoding file for `bfmin`, including `movprfx` examples, exact bytes, unknown decoding without `sve-b16b16`, and round-trip disassembly.

Study note: this is the min counterpart to `bfmax.s`; paired reading helps map opcode-bit assignments within the BF16 arithmetic group.
