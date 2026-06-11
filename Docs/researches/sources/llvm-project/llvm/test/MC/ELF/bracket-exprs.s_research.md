# Research: sources/llvm-project/llvm/test/MC/ELF/bracket-exprs.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/bracket-exprs.s`
Exercises bracketed assembler expressions inside `.if`, including nested brackets and bitwise/arithmetic evaluation. This is parser/evaluator coverage rather than ELF-specific semantics, but it lives here because the GNU-style assembler front end is shared.
