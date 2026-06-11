# Research: sources/llvm-project/llvm/test/MC/X86/RDPMC-32.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/RDPMC-32.s`
- Purpose: single-instruction 32-bit encoding test for `rdpmc`.
- Important symbols/configuration: fixed opcode `0f 33`, assembled under `i386-unknown-unknown`.
- Integration role and risks: catches accidental opcode/parser regressions for a privileged-ish read instruction, but nothing else.
