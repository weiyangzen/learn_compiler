# Research: sources/llvm-project/llvm/test/MC/AArch64/mov-expr-as-immediate.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/mov-expr-as-immediate.s`
Purpose: checks that label differences can be folded into `mov` immediates and that relocatable expressions still work with explicit fixup syntax. Key cases are `1b-0b`, `0b-1b`, and `#:abs_g0_s:1b`; integration is immediate folding plus relocation emission for symbol references.
