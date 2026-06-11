# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/does-not-substitute-within-limit/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-recursive-substitution/does-not-substitute-within-limit/lit.cfg`
Same substitution chain as above, but with `config.recursiveExpansionLimit = 2`. Purpose is to force a recursion-limit failure before `%rec5` can fully collapse. Risk/study note: this is a configuration validation fixture.
