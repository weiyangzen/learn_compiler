# Research: sources/llvm-project/llvm/test/MC/ARM/lower-upper-errors.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/lower-upper-errors.s`
Purpose: parse-time diagnostics for immediate expressions requiring split relocation syntax like `:lower16:` or Thumb byte-field variants. Important symbols are `movs/adds` with `#foo`, `movw/movt #foo`, wide `adds`/`add` cases, and invalid modifier combinations like `:lower16:` on `movs`. Integration role is operand parser guidance for relocatable immediates; risk is architecture-dependent acceptance between Thumb1 and Thumb2.
