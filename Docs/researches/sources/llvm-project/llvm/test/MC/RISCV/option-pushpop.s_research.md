# Research: sources/llvm-project/llvm/test/MC/RISCV/option-pushpop.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/option-pushpop.s`
State-stack regression spanning relax, rvc, and pic/nopic. It proves nested `.option push/pop` restores all tracked feature state, affecting whether `call` emits `R_RISCV_RELAX`, whether `addi` compresses, and whether `la` uses GOT or plain PC-relative form; the risk is partial restoration when multiple state dimensions interact.
