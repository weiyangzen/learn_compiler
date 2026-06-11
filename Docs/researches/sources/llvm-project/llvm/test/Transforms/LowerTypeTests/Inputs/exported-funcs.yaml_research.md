# Research: sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/exported-funcs.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/exported-funcs.yaml`
Purpose: export summary fixture focusing on externally visible/addrtaken functions and aliases. Important schema: root `42` references two addrtaken GUIDs with two type tests; extra nodes model external/internal linkage plus `Aliasee` relationships for `alias1` and `alias2`. Integration: used to validate export decisions and alias handling. Risks/study notes: `alias2` comment says “weak” while `Linkage: 0` is labeled external in nearby entries, so the explanatory comment may deserve scrutiny.
