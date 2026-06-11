# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-define/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-define/lit.cfg`
Rich `ShTest` config for DEFINE/REDEFINE testing. Important symbols are `execute_external=False`, a carefully ordered set of `config.substitutions.insert(0, ...)` entries for recursive/global substitutions, ambiguous-pattern fixtures that DEFINE/REDEFINE should reject, duplicate exact matches, and optional `config.recursiveExpansionLimit` from a param. Integration role is core substitution parsing and expansion-order coverage. Risk/study note: ordering is the point of the file; changing insertion order would change semantics.
