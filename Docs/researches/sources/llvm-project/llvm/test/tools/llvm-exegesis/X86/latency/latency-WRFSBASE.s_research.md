# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-WRFSBASE.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-WRFSBASE.s`
Purpose: similar unsupported-opcode coverage for `WRFSBASE` and `WRFSBASE64`. Important bits: both mnemonics should match a common unsupported message. Dependencies/integration: protects against accidentally trying to benchmark privileged state-manipulation instructions. Risks/study notes: regex permits either 32/64 spelling.
