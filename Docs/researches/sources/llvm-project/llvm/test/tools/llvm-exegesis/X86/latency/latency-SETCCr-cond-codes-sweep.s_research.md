# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-SETCCr-cond-codes-sweep.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-SETCCr-cond-codes-sweep.s`
Purpose: tests condition-code configuration enumeration for `SETCCr`. Important bits: first run checks some valid immediate, second run with `--max-configs-per-opcode=256` expects all condition codes `0x0` through `0xf`. Dependencies/integration: config-generator sweep behavior for enum-like immediates. Risks/study notes: very direct mapping from operand domain to produced configs.
