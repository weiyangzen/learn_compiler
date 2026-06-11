# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-prepare-all-snippets-exhaustively.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-prepare-all-snippets-exhaustively.s`
Purpose: stress test that exhaustive inverse-throughput snippet preparation does not crash. Important bits: `-opcode-index=-1`, huge `--max-configs-per-opcode`, and no `FileCheck`. Dependencies/integration: broad coverage of snippet-generator search space. Risks/study notes: runtime-sensitive, Linux-only by comment, and intentionally non-deterministic in output volume.
