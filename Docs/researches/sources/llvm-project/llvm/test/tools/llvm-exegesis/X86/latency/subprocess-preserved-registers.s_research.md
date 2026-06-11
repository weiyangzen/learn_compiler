# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-preserved-registers.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-preserved-registers.s`
Purpose: verifies exegesis preserves general-purpose registers across subprocess setup/ioctl work. Important bits: many `DEFREG` annotations, repeated `cmpq`/`cmovneq` checks, and syscall exit with failure flag in `%r15`. Dependencies/integration: regression coverage for register-save/restore logic in subprocess mode. Risks/study notes: strong functional test across a large preserved-register set.
