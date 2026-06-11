# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/loop-register.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/loop-register.s`
Purpose: checks loop repetition mode uses the expected loop register/save-restore sequence. Important bits: debug-only assembly output should show `str x19`, `mov x19, #10000`, `subs`, `b.ne`, `ldr x19`, `ret`. Dependencies/integration: validates the loop repetitor’s register-allocation convention. Risks/study notes: marked unsupported broadly because stage2 builds can perturb prologue generation.
