# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r3/valid.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r3/valid.s`
Purpose: positive suite for r3; mostly same breadth as r2 with r3-legal instruction set.
Important symbols/configuration: retains r2 additions, base alias/fixup checks, and printer checks; no obvious major r3-only opcode additions in visible content.
Dependencies/integration: regression guard that r3 does not lose r2 functionality.
Risks: duplication with r2 means maintenance burden; divergence can be accidental.
Study notes: this file reads more like “r3 inherits r2 behavior” than a distinct feature test.
