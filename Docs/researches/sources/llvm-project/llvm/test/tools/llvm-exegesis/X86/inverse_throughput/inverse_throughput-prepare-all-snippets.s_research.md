# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-prepare-all-snippets.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-prepare-all-snippets.s`
Purpose: cheaper non-exhaustive variant of the previous smoke test. Important bits: same all-opcodes flow but `--max-configs-per-opcode=1`. Dependencies/integration: validates wide traversal quickly. Risks/study notes: useful for catching crashes without depending on exact benchmark counts.
