# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/srsra.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srsra.s`
Positive encoding/disassembly test for `srsra` endpoint immediates and one legal `movprfx` case. It binds bytes and feature gating for the signed rounding shift-right-accumulate family; study note is the absence of predicate operands compared with `srshr.s`.
