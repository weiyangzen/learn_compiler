# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-multi-section.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-multi-section.s`
Purpose: verifies ISA mapping state is section-local. `.text.a` contains a V-enabled region followed by base `nop`; `.text.b` starts with raw V bytes that must stay `<unknown>` until it explicitly enables `+v`. Integration role is per-section storage of mapping-symbol regions; risk is cross-section leakage.
