# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pext-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pext-diagnostics.s`
Purpose: negative test for predicate extract `pext`. Symbols/config: validates 1- or 2-predicate operand forms, suffix consistency, `pn8..pn15` restriction, and per-width lane ranges (`[0,1]` or `[0,3]`). Deps/integration: targets MC parsing for predicate tuple syntax and lane immediates. Risks/study: lane ranges depend on operand form, so this guards easy off-by-one mistakes in matcher tables.
