# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32e-zcmp-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32e-zcmp-invalid.s`
Same shape as the previous file but for standard `zcmp` mnemonics (`cm.push`, `cm.pop`, `cm.popret`). It ensures RV32E rejects high registers both in assembly and disassembly; study note: this is a compact regression for architectural register-subset constraints, not encoding variety.
