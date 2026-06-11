# Research: sources/llvm-project/llvm/test/MC/ARM/arm-aliases.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-aliases.s`
- Purpose/config: alias canonicalization test for ARM data-processing instructions with zero shifts.
- Key coverage/integration/risk: confirms `lsl/lsr/asr/ror #0` print back as unshifted operands for `add/sub/eor/orr/and/bic`; protects pretty-print normalization and assembler/parser round-tripping.
