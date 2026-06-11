# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/RISCV/riscv-relocs.yaml

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/RISCV/riscv-relocs.yaml`
Relocation-heavy ELF test that checks how `llvm-dwarfdump` resolves RISC-V relocations on repeated `DW_AT_high_pc` attributes in `.debug_info`. It defines 14 relocation cases across `R_RISCV_NONE`, `32/64`, PC-relative, SET/SUB, and ADD/SUB sizes, with inline comments describing expected arithmetic and `FileCheck` lines asserting final printed values. Dependencies are on `yaml2obj` and relocation-resolution logic inside dwarfdump. Main risk is that the test encodes expected semantics numerically in comments and symbol values, so any backend relocation rule change requires painstaking byte-level updates.
