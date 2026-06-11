# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-prepare-all-snippets-exhaustively.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-prepare-all-snippets-exhaustively.s`
Purpose: exhaustive all-opcodes uops snippet-preparation smoke test. Important bits: `-opcode-index=-1`, very large `--max-configs-per-opcode`, no content assertions. Dependencies/integration: broad crash-detection over the uops snippet generator. Risks/study notes: Linux-only by comment due to runtime cost.
