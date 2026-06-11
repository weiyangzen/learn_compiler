# Research: sources/llvm-project/llvm/test/MC/RISCV/fde-reloc.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/fde-reloc.s`
- Purpose: checks `.eh_frame` FDE relocation emission for a simple function.
- Important symbols/config: with both `+relax` and `-relax`, `.rela.eh_frame` must contain `R_RISCV_32_PCREL .L0`, and the hex dump is checked to ensure symbolic-difference encoding is preserved.
- Dependencies/integration: couples CFI emission, ELF relocation generation, and RISC-V PC-relative relocation policy.
- Risks/study notes: the comment highlights the core requirement: paired relocations are not the point here; preserving the symbolic difference in unwind info is.
