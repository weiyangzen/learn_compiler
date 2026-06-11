# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-livein.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-livein.s`
Purpose: positive subprocess test combining memory annotations with live-in register handling. Important bits: `MEM-DEF`, `MEM-MAP`, `LIVEIN R14`, then a store through `%rax`; only successful measurements are required. Dependencies/integration: validates coexistence of annotated memory mapping and live-in preservation. Risks/study notes: good regression target for snippet setup ordering.
