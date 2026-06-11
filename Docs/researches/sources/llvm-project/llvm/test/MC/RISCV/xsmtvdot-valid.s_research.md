# Research: sources/llvm-project/llvm/test/MC/RISCV/xsmtvdot-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xsmtvdot-valid.s`
Positive encoding and feature-gating coverage for the SpacemiT X60 vector dot-product family. It uses `-mcpu=spacemit-x60` rather than a raw `-mattr`, checks many signed/unsigned and slide variants, and verifies the generic “requires `XSMTVDot`” diagnostic when the CPU feature is absent. Integration role is opcode-table coverage for the whole family. Risk: because only `show-encoding`/objdump are used, finer operand constraints are left to the invalid file. Study note: the progression `vmadot`, `vmadot1`, `vmadot2`, `vmadot3` suggests slide-position variants encoded by funct bits.
