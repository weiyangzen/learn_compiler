# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-fused.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-fused.s`
- Purpose: tests branch alignment for macro-fused instruction pairs.
- Important symbols/configuration: split into `foo.s` and `bar.s` via `split-file`; `cmp`/`jne` should align as a fused pair, while `cmp`/`jo` should not be treated as fused.
- Integration role: validates fusion-aware branch alignment and NOP insertion behavior.
- Risks/study notes: fusion policy is encoded in the assembler pass, so these checks are intentionally policy-sensitive.
