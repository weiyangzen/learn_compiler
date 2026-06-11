# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess.s`
Purpose: minimal successful subprocess benchmark on X86. Important bits: three `XMM` registers initialized and one `vhaddps` instruction, expecting normal measurements. Dependencies/integration: baseline subprocess-mode execution path. Risks/study notes: good first file to compare against more specialized subprocess tests.
