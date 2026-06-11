# Research: sources/llvm-project/llvm/test/MC/RISCV/macho.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/macho.s`
Basic RISC-V Mach-O smoke test covering text, raw data directives, disassembly, and symbol visibility. Its main point is that uppercase local labels like `Lfoo` are suppressed from `llvm-nm` while normal/global symbols remain visible, so the risk area is Mach-O symbol classification.
