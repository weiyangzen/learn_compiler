# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfminnm.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfminnm.s`
Positive `bfminnm` coverage under `+sme2,+sve-b16b16`, with the usual encode/disassemble/round-trip harness over pair and quad tuple forms. It is primarily a mnemonic/opcode regression test; the visible risk is the same as the other BF min/max files: repetitive tables are easy to desynchronize.
