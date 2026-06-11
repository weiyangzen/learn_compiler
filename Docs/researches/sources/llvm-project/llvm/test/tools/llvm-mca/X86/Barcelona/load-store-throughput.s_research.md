# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/load-store-throughput.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/load-store-throughput.s`
Six `LLVM-MCA` regions measure mixed load/store throughput for byte, word, dword, qword, MMX, and XMM moves, with scheduler and dispatch stats enabled. Integration role is to pin Barcelona’s dual-load/dual-store-address balance, `SBPort23` load pressure, `SBPort4` store pressure, and scheduler-full saturation pattern; risk: `movaps` loads have slightly higher latency and MMX stores are marked side-effecting, so not all widths are perfectly interchangeable.
