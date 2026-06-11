# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-LEA64r.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-LEA64r.s`
Purpose: simpler LEA latency config test. Important bits: duplicate and loop modes should each yield two distinct addressing-mode configs. Dependencies/integration: validates config exploration for a memory-form opcode. Risks/study notes: useful baseline before reading the more involved `LEA64_32r` variant.
