# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/validation-counters.asm

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/validation-counters.asm`
Purpose: tests exegesis validation-counter plumbing across modes and execution backends. Important bits: `--validation-counter=instructions-retired` must cause the counter to be printed in latency/inprocess, latency/subprocess, and uops/subprocess runs. Dependencies/integration: validates perf-counter collection beyond the primary measurement. Risks/study notes: high-level output only; no exact values asserted.
