# Research: sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-option-rvc-dedup.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-option-rvc-dedup.s`
Special-case dedup test where C is already enabled by `-mattr=+c`. Neither `.option rvc` nor `.option arch, +c` should emit a second `$x...` mapping symbol, so this file isolates the no-op feature transition path and guards against redundant symbol emission.
