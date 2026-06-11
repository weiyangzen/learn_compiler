# Research: sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-option-rv32.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-option-rv32.s`
rv32 mapping-symbol state-machine test for `.option rvc/norvc/arch/push/pop`. It validates lazy emission, deduplication, nested push/pop restoration, and canonical ISA-string spelling in `$xrv32...` symbols; the risk is incorrect stack restore or extra/missing mapping symbols when feature state changes.
