# Research: sources/llvm-project/llvm/test/MC/ARM/inst-directive-emit.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/inst-directive-emit.s`
Purpose: ensures `.inst.w` prints back as separate `inst.w` directives in assembly output for Thumb functions. Important symbols are `emit_asm` and `.inst.w 0xf2400000, 0xf2c00000`; configuration uses assembly output, not object bytes. Integration role is asm-printer round-tripping for raw instruction directives; study note: it preserves instruction granularity instead of collapsing into `.short`/`.word`.
