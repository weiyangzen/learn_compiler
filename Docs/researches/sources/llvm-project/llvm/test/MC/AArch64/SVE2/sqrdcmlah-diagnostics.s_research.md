# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdcmlah-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdcmlah-diagnostics.s`
Negative test for `sqrdcmlah`, covering illegal width combinations, restricted indexed source register ranges, lane bounds (`h[0..3]`, `s[0..1]`), illegal complex rotations (only `0/90/180/270` allowed), and predicated `movprfx` hazards. This is one of the richer parser files because it exercises width, lane, register-class, and immediate validation simultaneously.
