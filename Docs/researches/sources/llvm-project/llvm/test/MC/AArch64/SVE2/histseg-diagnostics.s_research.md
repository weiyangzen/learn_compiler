# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/histseg-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/histseg-diagnostics.s`
Purpose: negative tests for `histseg`, rejecting anything but byte elements and banning use after either plain or predicated `movprfx`. Integration role is validator coverage for another histogram instruction with simple operand syntax but strict width rules. Risk is mainly exact error-text stability. Study note: both `movprfx z31, z6` and `movprfx z31.b, p0/m, z6.b` are treated as making the following instruction unpredictable.
