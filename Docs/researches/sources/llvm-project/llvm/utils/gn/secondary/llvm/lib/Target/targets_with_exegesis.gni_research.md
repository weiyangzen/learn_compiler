# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets_with_exegesis.gni

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets_with_exegesis.gni`
Purpose: computes which selected targets support llvm-exegesis add-ons. Key symbol: `targets_with_exegesis` limited to `AArch64`, `Mips`, `PowerPC`, `RISCV`, `X86`. Integration: appended into exegesis library deps. Risks/study: backend enablement here directly controls exegesis feature availability.
