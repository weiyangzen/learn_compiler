# Research: sources/llvm-project/llvm/test/MC/RISCV/xrivosvizip-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xrivosvizip-invalid.s`
Negative test for experimental `xrivosvizip` vector zip/unzip instructions. It focuses on overlap constraints: destination vector group may not overlap either source group, and masked form forbids destination overlap with mask register `v0`. Integration role is semantic operand-constraint coverage beyond simple parsing. Risk: only one mnemonic is sampled, so other instructions rely on shared validation code. Study note: overlap between the two source groups is intentionally allowed, as shown in the valid companion.
