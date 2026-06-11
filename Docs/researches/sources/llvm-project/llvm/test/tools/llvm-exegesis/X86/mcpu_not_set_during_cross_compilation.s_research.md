# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/mcpu_not_set_during_cross_compilation.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/mcpu_not_set_during_cross_compilation.s`
Purpose: negative test that cross-compiling exegesis runs require explicit `-mcpu`. Important bits: target triple is RISC-V while command omits `-mcpu`, expecting an instructive error with `-mcpu=help`. Dependencies/integration: command-line validation for cross-target execution/assembly. Risks/study notes: notable because it lives under X86 tests but targets cross-compilation behavior generically.
