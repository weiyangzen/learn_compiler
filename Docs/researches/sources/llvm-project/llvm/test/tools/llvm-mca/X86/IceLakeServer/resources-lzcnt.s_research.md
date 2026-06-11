# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-lzcnt.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-lzcnt.s`
Purpose: scheduler regression for `lzcnt` word/dword/qword forms. Important symbols/config: reg and memory forms only; register forms are 1 uOp, 3-cycle latency, 1.00 throughput, memory forms add one load uOp and rise to 8-cycle latency. Dependencies/integration: validates ABM/LZCNT-specific entries rather than sharing generic integer ALU costs. Risks/study notes: it intentionally mirrors the `popcnt`/`tzcnt` style tests, so divergences between those families are easy to audit.
