# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f16mm-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f16mm-diagnostics.s`
Purpose: negative coverage for the FP8->FP16 `fmmla` flavor under `+sve2,+f8f16mm`. It rejects bad destination widths, redirects `.s/.h/.h` forms toward `sve-f16f32mm`, and `.s/.s/.s` toward `f32mm`. Integration role is ensuring the instruction matcher routes unsupported operand shapes to the correct extension diagnostics. Study note: this file demonstrates how one mnemonic fans out across multiple extension families.
