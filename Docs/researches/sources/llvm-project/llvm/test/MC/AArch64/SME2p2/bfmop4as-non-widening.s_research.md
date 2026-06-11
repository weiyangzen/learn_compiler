# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-non-widening.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-non-widening.s`
- Purpose: positive encoding/disassembly test for non-widening `bfmop4a` and `bfmop4s`.
- Key symbols/config: covers single-vector, single+list, list+single, and list+list forms; verifies `za?.h` destinations and exact bytes; checks missing-feature failure text includes both `sme-b16b16` and `sme-mop4`.
- Integration role: ensures assembler, disassembler, and re-encoder agree on all operand forms.
- Risks/study notes: any operand pretty-print normalization change must still match the explicit `CHECK-INST` brace formatting.
