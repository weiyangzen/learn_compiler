# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddwb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddwb-diagnostics.s`
Purpose: negative validation for `saddwb`, rejecting invalid same-width forms and post-`movprfx` use. Integration role is semantic coverage for signed add wide bottom-half, where destination and first source are wide and second source is narrow. Study note: this family is “wide” rather than “long,” so the destination width matches the accumulator, not a newly widened result.
