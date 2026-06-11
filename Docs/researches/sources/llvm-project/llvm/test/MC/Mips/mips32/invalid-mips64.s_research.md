# Research: sources/llvm-project/llvm/test/MC/Mips/mips32/invalid-mips64.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32/invalid-mips64.s`
This isolates 64-bit-only integer instructions (`dclo`, `dclz`, `dneg`, `dnegu`) and proves they remain unavailable when the CPU is `mips32`, even under a `mips64` triple. Integration role: it prevents target-width configuration from silently enabling ISA-width semantics.
