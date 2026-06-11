# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sh-sve-only.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sh-sve-only.s`
MC regression for `ld1sh` variants that require SVE but not SME/streaming mode. It covers scalar+vector addressing with `uxtw`/`sxtw` and `lsl #1`, plus vector+immediate forms up to `#62`; integration-wise this guards feature gating and exact opcode selection for the SVE-only decoder path.
