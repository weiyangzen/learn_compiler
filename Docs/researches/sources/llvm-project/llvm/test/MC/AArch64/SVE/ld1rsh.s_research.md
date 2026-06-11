# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsh.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsh.s`
Purpose: positive encode/decode tests for `ld1rsh` into `.s/.d` vectors with immediate offsets up to `#126`. Important symbols: canonical vector-list output and width-specific encodings. Integration role: regression guard for sign-extending halfword replicated loads. Risks/study notes: narrow file; most semantic complexity lives in the diagnostics sibling.
