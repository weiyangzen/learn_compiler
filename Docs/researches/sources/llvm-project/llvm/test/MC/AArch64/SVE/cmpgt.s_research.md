# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpgt.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpgt.s`
Positive MC test for SVE `cmpgt`, covering predicate result generation from vector/vector and vector/immediate forms. It checks `llvm-mc` encodings, `llvm-objdump` round-trips, feature gating (`+sve` or `+sme`), and `<unknown>` output when disassembling without SVE; study the element-size bits and the signed immediate range encoded here as `[-16, 15]`.
