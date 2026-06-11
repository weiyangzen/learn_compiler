# Research: sources/llvm-project/llvm/test/MC/RISCV/option-mix.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/option-mix.s`
Regression for mixing option push/pop with `la` pseudos and explicit `%pcrel_hi/%lo` pairs. The key study point is that temporary anchors like `.Lpcrel_hi*` and `.Ltmp*` must still match their corresponding `%pcrel_lo` uses correctly even when relax mode changes between expansions, including for local symbols whose offsets may fold differently.
