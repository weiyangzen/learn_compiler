# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/prfh-sve-only.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfh-sve-only.s`
Purpose: positive SVE-only tests for `prfh` non-streaming addressing forms. It covers `uxtw/sxtw/lsl #1` vector indexing and vector-base offsets up to `#62`. Study note: useful side-by-side with `prfd-sve-only.s` and `prfw-sve-only.s` to learn size-scaled address encodings.
