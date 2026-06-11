# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlbt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlbt-diagnostics.s`
Purpose: negative validation for `saddlbt`, rejecting invalid same-width forms and post-`movprfx` use. Integration role is semantic coverage for the bottom/top mixed add-long variant. Study note: the `bt` mnemonic indicates a lower destination accumulation with upper-half source selection, and the tests focus on width legality rather than documenting that behavior directly.
