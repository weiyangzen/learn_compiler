# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-align.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-align.s`
- Purpose: corner-case test for interaction between `.p2align` and branch-alignment logic.
- Important symbols/configuration: `--x86-align-branch=fused+jcc+call`; checks that a fused `cmp`/`jne` pair remains sane and that a preceding align directive does not break `call` placement.
- Integration role: validates that explicit alignment directives and automatic branch padding compose correctly.
- Risks/study notes: exact NOP placement is part of the regression surface.
