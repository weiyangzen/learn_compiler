# Research: sources/llvm-project/llvm/test/MC/ELF/relax-arith.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/relax-arith.s`
Large x86-64 test for relaxing arithmetic/immediate instructions to 16/32-bit immediate forms when symbol immediates require wider encodings. It covers `imul`, logical ops, adds/subs, compares, `push`, `adc`, and `sbb`, making it a broad backend relaxation reference.
