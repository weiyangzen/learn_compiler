# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-single.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-single.s`
- Purpose: matrix test where only one branch class is enabled at a time.
- Important symbols/configuration: five RUN lines for `jcc`, `jmp`, `indirect`, `call`, and `ret`; shared body and different check prefixes show which sites move under each policy.
- Integration role: concise option-semantics regression for the branch-alignment flags.
- Risks/study notes: very dense and useful as a reference for per-kind behavior.
