# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/does-not-substitute-no-limit/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/does-not-substitute-no-limit/lit.cfg`
Defines a chain of substitutions `%rec5 -> %rec4 -> ... -> STOP` but does not set `recursiveExpansionLimit`. Integration role is proving lit leaves substitutions non-recursive by default. No dependencies beyond `lit.formats`.
