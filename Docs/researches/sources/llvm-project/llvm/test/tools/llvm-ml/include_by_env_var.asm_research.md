# Research: sources/llvm-project/llvm/test/tools/llvm-ml/include_by_env_var.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/include_by_env_var.asm`
Purpose: same include test, but resolution comes from environment variable `INCLUDE`. Important symbols/configuration: no `/I`; run command injects `INCLUDE=%S`. Dependencies/integration: tests Windows-style environment-driven include search. Risks/study notes: distinguishes CLI include-path logic from environment fallback.
