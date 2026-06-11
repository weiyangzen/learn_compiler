# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-rvc.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-rvc.s`
Purpose: checks that `.option rvc`/`.option norvc` mapping symbols switch compressed decoding on and off per region. The same logical `nop` should alternate between 4-byte base encoding and `c.nop`. Integration role is per-region C-extension enablement; risk is decoder-width state not resetting correctly.
