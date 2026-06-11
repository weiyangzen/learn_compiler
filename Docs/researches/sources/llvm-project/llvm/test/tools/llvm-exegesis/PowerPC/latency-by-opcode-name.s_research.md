# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/PowerPC/latency-by-opcode-name.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/PowerPC/latency-by-opcode-name.s`
Purpose: PowerPC latency-mode smoke test. Important bits: `ADD8` assembled/measured on `powerpc64le-unknown-linux-gnu` with `pwr8`, and YAML must include register initialization. Dependencies/integration: exercises the PPC backend’s standard latency path. Risks/study notes: uses `assemble-measured-code`, so it is stronger than a pure prepare-only test.
