# Research: sources/llvm-project/llvm/test/MC/AArch64/LFI/tp.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LFI/tp.s`
LFI special-cases thread-pointer system register accesses: `mrs/msr tpidr_el0` are rewritten to loads/stores through `[x25, #16]`. This documents that thread-pointer state is virtualized in memory instead of exposed as a real system register under `aarch64_lfi`. Integration role is ABI emulation for TLS-related operations; risk is offset or reserved-register convention changes.
