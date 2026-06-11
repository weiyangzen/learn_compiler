# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcibi-linker-relaxation.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcibi-linker-relaxation.s`
Relocation/relaxation regression for `Xqcibi` interacting with standard relaxable control-flow. It verifies that relaxable calls/jumps get `R_RISCV_RELAX`, while `qc.e.bnei`/related Qualcomm branch relocations use `R_RISCV_VENDOR` + `R_RISCV_QC_E_BRANCH` and are intentionally not marked relaxable in the covered cases. Dependencies are `llvm-mc`, `llvm-objdump -dr`, `FileCheck`; integration role is assembler-to-object relocation policy validation. Risk: address literals in disassembly are layout-sensitive; study note: the core bug guard is “branching over something that itself may relax.”
