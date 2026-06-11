# Research: sources/llvm-project/llvm/test/MC/RISCV/option-nopic.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/option-nopic.s`
Validates that `.option nopic` forces `la` to lower to a plain PC-relative `auipc` + `addi` sequence, even when the driver is in position-independent mode. The important relocations are `R_RISCV_PCREL_HI20` and `R_RISCV_PCREL_LO12_I`; this is the non-GOT baseline for `la`.
