# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-state-on-hidden-func.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-state-on-hidden-func.s`
Purpose: verifies symbol Thumb/ARM state comes from definition/type context, not from a later `.hidden` directive. Important symbols are `hidden_arm_func`, `thumb_symbol_before_type`, and `thumb_symbol_after_type`, with symbol values showing low-bit clear/set expectations. Risk: this is subtle symbol-table behavior; changes in when MC marks a symbol as Thumb can regress hidden/local symbols without affecting code bytes.
