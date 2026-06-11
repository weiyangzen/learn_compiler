# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/tag-riscv-arch.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/tag-riscv-arch.s`
Purpose: verifies that `Tag_RISCV_arch` alone can enable decoding of vector, float, and double instructions. Key configuration is `.attribute 5, "rv64gcv"` and instructions `vsetvli`, `fadd.s`, `fld`, `fmul.d`, `vfsub.vv`. Integration role is attribute-driven feature enabling in linked or attribute-rich objects; risk is arch-string parser behavior.
