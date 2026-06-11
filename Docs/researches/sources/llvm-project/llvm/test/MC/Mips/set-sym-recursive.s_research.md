# Research: sources/llvm-project/llvm/test/MC/Mips/set-sym-recursive.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-sym-recursive.s`
Split-file test for recursive `.set` symbol definitions. `1.s` expects a cyclic-dependency error on `A` plus a later “expected relocatable expression” when emitting `.word A`; `2.s` checks `B` emits both cycle detection and unevaluable-expression diagnostics. This is about symbol-evaluation graph handling, not encoding.
