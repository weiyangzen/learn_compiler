# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-negative.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-negative.s`
- Purpose: captures currently incorrect but known behavior around labels/fault addresses and automatic padding.
- Important symbols/configuration: label placed immediately before `callq` and before faulting `cmpq (%rsi), %rdi`; checks show padding inserted ahead of the labeled address.
- Integration role: documents a known MC limitation and keeps its current behavior stable until a better control mechanism exists.
- Risks/study notes: this file intentionally codifies undesirable behavior.
