# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4d.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4d.s`
Positive SVE/SME-shared `ld4d` coverage. The file’s visible surface is base loads, `mul vl`, scalar+scalar `lsl #3`, and range-style printing; exact bytes make it a low-level regression against accidental opcode-table changes.
