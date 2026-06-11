# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/parallelism-groups/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/parallelism-groups/lit.cfg`
`ShTest` config that explicitly sets `lit_config.parallelism_groups["my_group"] = None` and assigns `config.parallelism_group = "my_group"`. This is a regression fixture for “group exists but has no limit yet” behavior. Study note: the TODO documents a missing validation/setter API in lit.
