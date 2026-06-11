# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/lit.local.cfg

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/lit.local.cfg`
Purpose: lit gate for RISC-V exegesis tests. Important bits: unsupported unless `"RISCV"` target is built. Dependencies/integration: target-level filtering only. Risks/study notes: unlike AArch64/PPC/X86 dirs, no host-triple restriction here.
