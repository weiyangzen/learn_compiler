# Research: sources/llvm-project/llvm/test/MC/ARM/variant-diagnostics.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/variant-diagnostics.s`
Purpose: rejects an invalid symbol variant suffix in `bx target(invalid)`. Important configuration is `.arch armv7`, and the only asserted behavior is variant-name validation. Study note: this touches relocation-expression parsing more than instruction encoding.
