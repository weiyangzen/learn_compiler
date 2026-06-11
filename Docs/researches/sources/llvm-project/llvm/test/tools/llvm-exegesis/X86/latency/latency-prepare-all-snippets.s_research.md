# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-prepare-all-snippets.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-prepare-all-snippets.s`
Purpose: cheaper all-opcodes latency snippet-preparation smoke test. Important bits: same flow as the exhaustive version but capped to one config per opcode. Dependencies/integration: broad health check for latency snippet generation. Risks/study notes: fast failure detector, not a semantic correctness test.
