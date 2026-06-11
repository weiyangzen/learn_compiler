# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecd-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecd-diagnostics.s`
Negative `sqdecd` test; it mirrors `sqdecb-diagnostics.s` but also validates vector `.d` forms and `movprfx` hazards on those vector forms. Integration role is width-specific operand validation for decrement-by-dword semantics.
