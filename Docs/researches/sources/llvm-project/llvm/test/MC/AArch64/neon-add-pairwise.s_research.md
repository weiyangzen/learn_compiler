# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-add-pairwise.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-add-pairwise.s`
Purpose: verifies pairwise add encodings for integer and FP vectors. Key symbols are `addp` and `faddp` across element widths including FP16; integration is pairwise arithmetic encoding, with risk in confusing pairwise vector ops with reduction forms.
