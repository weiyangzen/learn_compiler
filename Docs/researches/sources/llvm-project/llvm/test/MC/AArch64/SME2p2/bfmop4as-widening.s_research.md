# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-widening.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-widening.s`
- Purpose: positive encode/decode coverage for widening `bfmop4a`/`bfmop4s`.
- Key coverage: exercises all four operand-layout variants with `za?.s` destinations and half-precision sources; verifies feature gating on `sme-mop4`.
- Integration role: canonical backend acceptance test for these widening BFMOP4 encodings.
- Risks/study notes: the bit-pattern comments make it useful for mapping opcode field differences between `a` and `s` variants.
