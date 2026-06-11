# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1h.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1h.s`
Purpose: positive regression for `stnt1h` on `.s` and `.d` vector arrangements, including optional `x0`/`xzr` offsets and both syntax spellings. Risks are exact encoding bytes and the deliberate rejection of `+sme`.
