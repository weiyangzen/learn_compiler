# Research: sources/llvm-project/llvm/test/MC/RISCV/option-pic.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/option-pic.s`
Opposite of `option-nopic.s`: `.option pic` makes `la` lower through the GOT via `%got_pcrel_hi` and a load. The integration role is pseudo-instruction lowering under PIC state, and the main risk is load-mnemonic selection or PIC override logic drifting.
