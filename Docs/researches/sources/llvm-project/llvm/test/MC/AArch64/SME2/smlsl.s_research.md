# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsl.s

Source group: `group-006721-0c628cba9c2e`
Grouped report: `Docs/researches/groups/group-006721-0c628cba9c2e_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsl.s`
- Purpose: positive MC regression for `smlsl` instruction encodings and canonical disassembly.
- Key configuration: gated only by `+sme2`; RUN lines cover assembly, objdump disassembly, unknown disassembly without SME2, and byte-stream round-tripping.
- Coverage: `za.s` forms with `.h` operands, plain register operands, indexed-lane operands, `vgx2` and `vgx4` vector-list forms, and list-to-list forms. Alternate range syntax is normalized in `CHECK-INST`.
- Dependencies/integration: ties together MC parser, encoder, decoder, and feature checks for one SME2 opcode family.
- Risks/study notes: broad positive coverage, but only for the visible `za.s`/`.h` family in this file. The selected offsets (`0:1`, `2:3`, `4:5`, `6:7`, `10:11`, `14:15`) implicitly document legal slice shapes.
