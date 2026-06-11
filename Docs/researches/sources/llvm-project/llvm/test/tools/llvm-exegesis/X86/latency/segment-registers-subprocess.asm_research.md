# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/segment-registers-subprocess.asm

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/segment-registers-subprocess.asm`
Purpose: verifies subprocess mode correctly sets FS and GS bases from `DEFREG` annotations. Important bits: memory mappings matching those segment-base values, loads through `%fs:0` and `%gs:0`, conditional failure path via `cmovneq`, and explicit `syscall` exit. Dependencies/integration: exercises subprocess register-state initialization for segment registers plus mapped-memory access. Risks/study notes: strong functional test because failure becomes a nonzero child exit.
