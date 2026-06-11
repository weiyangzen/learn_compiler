# Research: sources/llvm-project/llvm/test/MC/AMDGPU/literalv216-err.s

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/literalv216-err.s`
Negative test for packed VOP2 literal behavior on `gfx900` and `gfx1010`. It shows GFX9 broadly disallows literal operands in these packed instructions, while GFX10 allows some literal use but still enforces “only one unique literal operand is allowed” in multi-literal `v_pk_mad_i16` cases. Dependencies are dual `not llvm-mc` runs and `GFX9`/`GFX10` error prefixes. Study note: this file complements `literalv216.s` by isolating the rule differences between packed-literal support and unique-literal constraints.
