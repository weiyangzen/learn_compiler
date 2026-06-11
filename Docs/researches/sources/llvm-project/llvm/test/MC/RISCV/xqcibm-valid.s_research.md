# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcibm-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcibm-valid.s`
Positive MC coverage for `Xqcibm`, including encodings for compress/expand, insert/extract, count-leading/trailing-ones, byte-reverse, register-indexed variants, and compressed aliases. `+zbs` is an explicit dependency for validating compression/alignment with standard `bexti`/`bseti` aliases, and the last block shows bidirectional aliasing between Qualcomm compressed forms and generic Zbs spellings. Integration role is encode/decode plus alias-priority coverage. Risk: alias expectations span both custom and standard extensions, so matcher ordering regressions are likely; study note: `qc.extu x11, x11, 1, 5` compressing to `qc.c.bexti` is a useful pattern summary.
