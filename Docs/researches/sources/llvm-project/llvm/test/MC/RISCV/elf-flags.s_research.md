# Research: sources/llvm-project/llvm/test/MC/RISCV/elf-flags.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/elf-flags.s`
- Purpose: checks ELF `e_flags` synthesis from selected ISA features.
- Important symbols/config: base ISA yields `0x0`; `+c` or `+zca` yields `EF_RISCV_RVC`; `+e` yields `EF_RISCV_RVE`; `+ztso` yields `EF_RISCV_TSO`.
- Dependencies/integration: connects feature bits chosen by `llvm-mc` to ELF header ABI flags.
- Risks/study notes: important nuance is that `+zca` also triggers the compressed-instruction ELF flag, so the test guards feature-to-flag equivalence rather than exact extension spelling.
