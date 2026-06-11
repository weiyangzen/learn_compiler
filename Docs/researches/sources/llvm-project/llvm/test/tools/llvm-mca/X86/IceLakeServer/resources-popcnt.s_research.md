# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-popcnt.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-popcnt.s`
Purpose: scheduler regression for scalar `popcnt`. Important coverage: word/dword/qword register and memory forms; reg forms are 1 uOp, 3-cycle latency, 1.00 throughput, and memory adds a load uOp with 8-cycle latency. Dependencies/integration: validates POPCNT entries separately from AVX-512 vector popcount. Risks/study notes: this pairs naturally with `lzcnt` and `tzcnt`; the visible equality between word/dword/qword costs is part of what this file guards.
