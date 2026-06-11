# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-pad-max-prefix.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-pad-max-prefix.s`
- Purpose: verifies prefix-padding budget does not cause the assembler to make a branch itself misaligned.
- Important symbols/configuration: `-x86-pad-max-prefix-size=5`; a `jmp` remains at `0x18`, and remaining space is filled with NOPs.
- Integration role: tests the heuristic that chooses between branch growth and NOP insertion.
- Risks/study notes: subtle policy file; it constrains optimization, not just correctness.
