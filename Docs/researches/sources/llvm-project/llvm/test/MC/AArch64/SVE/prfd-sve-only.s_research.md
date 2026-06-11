# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/prfd-sve-only.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfd-sve-only.s`
Purpose: positive SVE-only tests for `prfd` addressing modes disallowed in streaming mode. It covers `z.s`/`z.d` scalar+vector indices with `uxtw/sxtw/lsl #3` and vector-base offsets up to `#248`. Risk: these cases are primarily about precise address-shift validation and feature gating.
