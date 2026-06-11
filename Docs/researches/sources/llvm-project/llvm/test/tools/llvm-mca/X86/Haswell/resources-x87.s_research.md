# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-x87.s

Source group: `group-007115-537eedb7bb65`
Grouped report: `Docs/researches/groups/group-007115-537eedb7bb65_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-x87.s`

Purpose: regression coverage for Haswell x87/FPU-stack and environment-management instructions, including arithmetic, compares, transcendental ops, loads/stores, control-word/env save-restore, and `fxsave`/`fxrstor`-adjacent state instructions.

Important symbols/configuration: `RUN:` uses `x86_64` Haswell instruction tables. The file mixes stack-register forms (`%st`, `%st(i)`), memory forms, integer-to-x87 conversions, stateful env ops (`fldenv`, `fnstenv`, `frstor`, `fnsave`), and special functions like `f2xm1`, `fprem`, `fsqrt`, `fxtract`, `fyl2x`. `fwait` is normalized in checks as `wait`.

Dependencies/integration role: this is a scheduler-model contract for legacy x87 support, including instructions that interact with FP state and memory in ways unlike SSE/AVX. It ensures `llvm-mca` retains stable modeling for a niche but still-supported ISA area.

Risks/study notes: many x87 ops are marked side-effecting and several have very high synthetic latencies or opaque zeroed resource rows, reflecting modeling limits or special handling. Environment/state save-restore instructions dominate resource totals and are likely the most fragile rows if LLVM’s x87 modeling changes.
