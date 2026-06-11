# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-mixed.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-mixed.s`
- Purpose: tests mixed alignment classes in one layout so earlier padding changes later decisions.
- Important symbols/configuration: `--x86-align-branch=jcc+jmp+indirect+call+ret`; comments explain why the second branch’s placement depends on the first branch’s padding.
- Integration role: catches cross-site interactions in the branch-alignment pass.
- Risks/study notes: good study file for second-order layout effects.
