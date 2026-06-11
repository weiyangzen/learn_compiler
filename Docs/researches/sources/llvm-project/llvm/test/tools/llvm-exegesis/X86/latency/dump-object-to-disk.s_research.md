# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/dump-object-to-disk.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/dump-object-to-disk.s`
Purpose: verifies when exegesis advertises dumped objects and whether `assembled_snippet` generation depends on benchmark phase. Important bits: multiple runs across repetition modes and phases, `CHECK-ON/OFF` for helper text, custom dump filename, and disassembly containing `addps`/`retq`. Dependencies/integration: covers codegen, file emission, and user-facing diagnostics. Risks/study notes: broad but high-value regression file for phase behavior.
