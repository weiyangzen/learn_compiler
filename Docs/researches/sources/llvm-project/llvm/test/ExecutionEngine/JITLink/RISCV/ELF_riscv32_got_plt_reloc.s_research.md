# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_riscv32_got_plt_reloc.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_riscv32_got_plt_reloc.s`
Purpose: riscv32 GOT and PLT relocation test. `test_got` uses `%got_pcrel_hi` plus `%pcrel_lo` against `external_data`, and `test_plt` calls `external_func@plt`; integration checks both immediate encodings and generated GOT/stub contents.
