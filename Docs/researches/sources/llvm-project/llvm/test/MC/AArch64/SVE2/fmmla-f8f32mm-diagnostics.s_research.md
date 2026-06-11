# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f32mm-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f32mm-diagnostics.s`
Purpose: negative coverage for the FP8->FP32 `fmmla` flavor under `+sve2,+f8f32mm`. It rejects bad widths and uses alternate-feature diagnostics to point `.h` destinations to `f8f16mm`, `.h` sources to `sve-f16f32mm`, and `.s/.s/.s` to `f32mm`. Integration role is extension-selection validation across overlapping FMMLA mnemonics. Study note: this is a compact map of the FMMLA feature matrix.
