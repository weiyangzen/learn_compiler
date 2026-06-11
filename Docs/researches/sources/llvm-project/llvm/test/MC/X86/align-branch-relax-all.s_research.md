# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-relax-all.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-relax-all.s`
- Purpose: tests branch alignment with `--mc-relax-all`, including a configuration with extra prefix-padding budget.
- Important symbols/configuration: short and relaxed `jne` placements, plus fused `testb`/`jne` alignment cases.
- Integration role: covers interaction between “relax everything” mode and boundary padding.
- Risks/study notes: exact layout is sensitive because relaxation changes instruction size globally.
