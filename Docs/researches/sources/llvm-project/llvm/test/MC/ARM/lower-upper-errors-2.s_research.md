# Research: sources/llvm-project/llvm/test/MC/ARM/lower-upper-errors-2.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/lower-upper-errors-2.s`
Purpose: object-output-stage diagnostics for relocations that should have used `:lower16:`-style modifiers but were accepted initially. Important symbols are `adds r0, r0, #foo`, `add r9, r0, #foo`, and invalid `movs r11, :upper8_15:#foo`. Integration role is late relocation availability checking; study note: this file complements the earlier parse-time error tests.
