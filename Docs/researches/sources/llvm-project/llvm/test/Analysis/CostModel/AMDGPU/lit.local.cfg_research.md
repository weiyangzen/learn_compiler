# Research: sources/llvm-project/llvm/test/Analysis/CostModel/AMDGPU/lit.local.cfg

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/Analysis/CostModel/AMDGPU/lit.local.cfg`
- Purpose: target-gates AMDGPU cost-model tests.
- Key symbols/config: checks `"AMDGPU"` in `config.root.targets`.
- Dependencies/integration: lit local directory configuration.
- Risks/study notes: same pattern as other target-specific lit guards.
