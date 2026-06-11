# Research: sources/llvm-project/llvm/test/MC/RISCV/custom_reloc.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/custom_reloc.s`
- Purpose: tests `.reloc` handling for vendor/custom RISC-V relocation names in both emitted assembly and object reloc tables.
- Important symbols/config: uses `.reloc ., R_RISCV_VENDOR, ...` paired with vendor-specific/custom relocations like `R_RISCV_CUSTOM192`, `R_RISCV_QC_ABS20_U`, and `R_RISCV_NDS_BRANCH_10`. `CHECK-ASM` ensures labels are materialized for relocation attachment; `CHECK-OBJ` checks actual reloc records after `llvm-objdump -dr`.
- Dependencies/integration: relies on assembler support for named relocation kinds and ELF relocation emission, including addend formatting like `my_foo+0x1`.
- Risks/study notes: coverage is centered on syntax preservation and relocation emission, not linker semantics. It also implicitly checks that multiple `.reloc .` directives bind to the following instruction location as expected.
