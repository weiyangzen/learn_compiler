# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/type_dedup_v5/b.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/type_dedup_v5/b.s`
Purpose: second de-duplication input sharing the same type signature as `a.s` but a different split compile unit ID. Important bits: same type-unit header/signature, different compile-unit signature `-1709724327721109161`. Dependencies/integration: lets `llvm-dwp` prove TU de-dup happens independently from CU identity. Risks/study notes: minimal structure means failures likely point straight at indexing/dedup logic.
