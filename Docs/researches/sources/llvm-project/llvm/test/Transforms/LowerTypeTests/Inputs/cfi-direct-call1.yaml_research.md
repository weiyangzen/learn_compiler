# Research: sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/cfi-direct-call1.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/LowerTypeTests/Inputs/cfi-direct-call1.yaml`
Purpose: similar direct-call CFI fixture with multiple local defs and two declaration styles (`extern_decl`, `extern_weak`). Integration: tests import behavior around external and weak declarations. Risks/study notes: deliberately tiny, so semantics come from the consuming test, not the YAML alone.
