# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f16f32mm-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f16f32mm-diagnostics.s`
Purpose: negative tests for matrix multiply-accumulate `fmmla` under `+sve-f16f32mm`. It distinguishes wrong element-size families: `.b` forms complain about requiring `f8f32mm`, `.d` results are invalid width, and mixed `.h/.s` pairs are invalid width. Integration role is feature discrimination between multiple FMMLA ISA extensions. Study note: this file is valuable because it shows LLVM’s matcher prefers alternate-feature diagnostics when another FMMLA flavor exists.
