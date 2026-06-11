# Research: sources/llvm-project/llvm/test/MC/X86/hle-att.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/hle-att.s`
Purpose: encode smoke test for HLE standalone prefixes. Important symbols/config: zero-operand lines `xacquire` and `xrelease`, expecting raw bytes `0xf2` and `0xf3`. Integration role: checks prefix directives can stand alone in the MC stream; risk/study note: intentionally minimal.
