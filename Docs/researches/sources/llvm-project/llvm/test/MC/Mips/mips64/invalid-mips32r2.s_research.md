# Research: sources/llvm-project/llvm/test/MC/Mips/mips64/invalid-mips32r2.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64/invalid-mips32r2.s`
Purpose: negative test ensuring `di/ei` are rejected when only `mips64` CPU features are enabled on a 32-bit triple.
Important symbols/configuration: `not llvm-mc ... -triple=mips-unknown-linux -mcpu=mips64`; checks uniform “instruction requires a CPU feature not currently enabled”.
Dependencies/integration: validates feature gating independent of operand form (`di $s8` and bare `di`).
Risks: only checks message class, not feature name specificity.
Study notes: this is about ISA revision gating, not syntax.
