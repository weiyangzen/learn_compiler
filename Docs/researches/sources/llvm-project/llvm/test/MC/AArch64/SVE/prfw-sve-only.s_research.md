# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/prfw-sve-only.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfw-sve-only.s`
Purpose: positive SVE-only tests for `prfw` addressing modes not valid in SME streaming mode. It covers `uxtw/sxtw/lsl #2` vector indexing and vector-base immediate offsets up to `#124`. Study note: this is the word-sized sibling of `prfh-sve-only.s`/`prfd-sve-only.s`.
