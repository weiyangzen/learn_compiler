# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/st1q.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1q.s`
Positive test set for `st1q`, covering full horizontal/vertical space and both braced and unbraced spellings. The RUN lines follow LLVM’s standard MC/object/disassembly/round-trip pattern, and operand choices show the 16-tile namespace plus scaled addresses with `lsl #4`. Study note: compared with `st1d/st1w/st1h`, the lane selector is structurally simplified because only offset `0` is legal.
