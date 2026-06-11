# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zalrsc-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zalrsc-valid.s`
Positive test for RV64 `lr.d` and `sc.d` with all `.aq/.rl/.aqrl` suffixes under both `+a` and `+zalrsc`, plus RV32 rejection checks. Integration role is canonical encoding/feature gating for 64-bit LR/SC forms.
