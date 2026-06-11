# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/fcmp.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/fcmp.s`
Purpose: broad taxonomy test for LASX floating compare instructions across many predicate suffixes (`caf`, `cun`, `ceq`, `cueq`, `clt`, `cule`, `saf`, `sune`, etc.) and both `s`/`d` lane types. Role: guards a large compare-predicate encoding matrix and printer spelling. Risk/study note: because predicates are numerous, this file is especially important for table-driven decoder regressions.
