# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalt.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalt.s`
Positive encoding test for `smlalt` across direct and indexed forms, with `+sve2` and `+sme` accepted and plain AArch64 rejected. It integrates assembler, encoder, and objdump decoding paths and records canonical bytes plus `<unknown>` fallback without SVE2; study note is that only the opcode field differs from `smlalb`, so this file is useful for opcode-family comparison.
