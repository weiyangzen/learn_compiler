# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sh.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sh.s`
Positive `ld1sh` coverage for forms shared by SVE and SME. The visible matrix covers base `[x0]`, `mul vl` offsets for `.s`/`.d`, and scalar+scalar addressing with required `lsl #1`; study this file together with the diagnostics variant to see which shapes are legal versus merely similar-looking.
