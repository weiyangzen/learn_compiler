# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bftmopa.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bftmopa.s`
- Purpose: positive test for non-widening and widening `bftmopa`.
- Key symbols/config: splits coverage into non-widening `za?.h` and widening `za?.s`; checks instruction bytes, feature gating, objdump rendering, and re-encoding.
- Integration role: validates TMOP instruction encoding across both accumulation widths.
- Risks/study notes: compare this with `ftmopa.s` to see the common TMOP operand skeleton reused across element types.
