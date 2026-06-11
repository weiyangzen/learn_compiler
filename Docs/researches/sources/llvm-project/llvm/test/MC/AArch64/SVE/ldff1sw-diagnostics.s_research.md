# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sw-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sw-diagnostics.s`
Negative parser coverage for signed-word first-fault loads `ldff1sw`. The file rejects `.s`, enforces `p0..p7`, requires scalar+scalar `lsl #2`, requires scalar+vector `#2`, constrains vector+immediate indices to multiples of 4 in `[0, 124]`, and checks `movprfx` rejection.
