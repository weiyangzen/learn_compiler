# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/loop-register.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/loop-register.s`
Purpose: verifies snippet-file annotation can select the loop register. Important bits: `LLVM-EXEGESIS-LOOP-REGISTER R12` plus a simple `addq`, and the test only checks that measurements are produced. Dependencies/integration: exercises snippet parser and loop repetitor customization. Risks/study notes: behavior is mostly indirect because the chosen register is not asserted in disassembly here.
