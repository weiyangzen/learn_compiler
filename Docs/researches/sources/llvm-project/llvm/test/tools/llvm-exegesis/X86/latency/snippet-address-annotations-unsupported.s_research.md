# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/snippet-address-annotations-unsupported.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/snippet-address-annotations-unsupported.s`
Purpose: negative counterpart to memory-annotation support, but for snippet-address annotation. Important bits: `LLVM-EXEGESIS-SNIPPET-ADDRESS 10000` without subprocess mode must error. Dependencies/integration: same gating path as memory annotations. Risks/study notes: redundant by design, covering both annotation families.
