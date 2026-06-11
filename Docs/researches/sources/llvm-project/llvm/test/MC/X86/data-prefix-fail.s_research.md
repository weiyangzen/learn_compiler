# Research: sources/llvm-project/llvm/test/MC/X86/data-prefix-fail.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/data-prefix-fail.s`
Purpose: cross-mode diagnostics for `data16`/`data32` prefixes. Important symbols/config: `data32 lgdt 0`, `data16 lgdt 0`, and `data16 call 0`, with expected “unsupported in 64-bit mode” and “redundant” errors depending on target mode. Integration role: tests parser+encoder rules for explicit data-size prefixes as standalone directives and as instruction prefixes; risk/study note: good reference for when prefix directives are semantic, redundant, or illegal.
