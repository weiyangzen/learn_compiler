# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-prefix.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-prefix.s`
- Purpose: checks alignment safety when explicit instruction prefixes are present.
- Important symbols/configuration: `CS`, `GS`, `data16`, `lock`, `rex64`, and `xacquire` prefix forms before `jmp`/`call`.
- Integration role: ensures automatic padding does not split a prefix from the instruction it prefixes.
- Risks/study notes: some prefixes are unusual on these instructions; the test is about assembler preservation, not CPU usefulness.
