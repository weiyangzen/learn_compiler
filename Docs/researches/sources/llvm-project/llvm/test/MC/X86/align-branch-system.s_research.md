# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-system.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-system.s`
- Purpose: tests semantic-safety exclusions for instructions with one-instruction interrupt-shadow behavior.
- Important symbols/configuration: `sti`, `mov %rax,%ss`, `mov %esi,%ss`, `movw %si,%ss`, and memory loads into `%ss`, all followed by `jmp`.
- Integration role: ensures padding is not inserted between these system instructions and the following branch.
- Risks/study notes: ISA-specific safety rule; without this file, a purely layout-driven pass could be wrong.
