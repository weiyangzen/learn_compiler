# Research: sources/llvm-project/llvm/test/MC/ARM/arm-movt-movw-absolute-pass.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-movt-movw-absolute-pass.s`
Purpose: validates absolute expression handling for `movw/movt` relocation fragments when the expression is still in range after adding `65536`. Important symbols/config: labels `a`/`b`, `#:lower16:` and `#:upper16:` modifiers, object emission plus disassembly through `llvm-objdump`; integration role: checks assembler-to-object relocation lowering and objdump decode path; study note: expected result is materialized immediates `#0x8` and `#0x1`, so this is a compact example of split-16 expression folding.
