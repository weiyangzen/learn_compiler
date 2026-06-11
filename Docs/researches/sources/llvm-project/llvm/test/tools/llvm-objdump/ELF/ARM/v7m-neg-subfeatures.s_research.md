# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7m-neg-subfeatures.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7m-neg-subfeatures.s`
Purpose: negative Thumb M-profile test where advertised `Tag_FP_arch, 0` blocks VFP decoding. Important symbols are `vfp2` and `vfp4`, both in `.thumb`, with only `CHECK-NOT` expectations. Integration role is another attribute-suppression path; risk is weaker than positive tests because it only asserts absence.
