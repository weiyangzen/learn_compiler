# Research: sources/llvm-project/llvm/test/CodeGen/MIR/Generic/lit.local.cfg

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/MIR/Generic/lit.local.cfg`
- Purpose: disables generic MIR tests if the build lacks a native target feature.
- Key symbols/config: `if "native" not in config.available_features`.
- Dependencies/integration: lit.
- Risks/study notes: unlike backend-name checks, this is environment-sensitive.
