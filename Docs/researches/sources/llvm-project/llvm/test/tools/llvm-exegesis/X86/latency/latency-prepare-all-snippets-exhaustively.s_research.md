# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-prepare-all-snippets-exhaustively.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-prepare-all-snippets-exhaustively.s`
Purpose: exhaustive all-opcodes latency snippet-preparation smoke test. Important bits: huge `--max-configs-per-opcode`, `-opcode-index=-1`, and no output assertions beyond not crashing. Dependencies/integration: mass traversal of latency snippet-generation logic. Risks/study notes: unstable benchmark counts are explicitly acknowledged.
