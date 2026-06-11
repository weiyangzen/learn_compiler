# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/prfb-sve-only.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfb-sve-only.s`
Purpose: positive tests for `prfb` addressing modes that are legal only in non-streaming SVE, not SME streaming mode. Important cases include scalar+vector `z.s/z.d` indexed addressing and vector-base immediate forms. Study note: feature gating here is `requires: sve`, not `sve or sme`, which distinguishes streaming restrictions from core SVE support.
