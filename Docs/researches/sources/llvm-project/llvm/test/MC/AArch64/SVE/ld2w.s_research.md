# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2w.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2w.s`
Positive assembler/disassembler test for `ld2w` under `+sve` and `+sme`. Coverage is intentionally small but representative: base, `mul vl`, and scalar+scalar `lsl #2`, all tied to exact encodings and unknown-disassembly fallback when SVE is disabled.
