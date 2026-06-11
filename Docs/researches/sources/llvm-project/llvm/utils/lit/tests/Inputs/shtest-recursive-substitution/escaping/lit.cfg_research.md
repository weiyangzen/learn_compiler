# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/escaping/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/escaping/lit.cfg`
Defines `%rec1 -> %%s` and `%rec2 -> %rec1`, with recursion limit 5. Integration role is ensuring recursive substitution respects `%` escaping instead of over-expanding into format-style tokens. No special dependencies.
