# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-32bit.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-32bit.s`
- Purpose: smoke test that automatic branch alignment works in 32-bit mode.
- Important symbols/configuration: `--x86-align-branch-boundary=32 --x86-align-branch=jmp`; `31` `int3` bytes set the `jmp` up against a boundary.
- Integration role: exercises the assembler layout/padding pass outside 64-bit mode.
- Risks/study notes: minimal coverage, but it isolates the mode dependency cleanly.
