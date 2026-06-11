# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2w-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2w-diagnostics.s`
Negative diagnostics for `ld2w`. The file checks multiple-of-2 `mul vl` offsets, required `lsl #2` in scalar+scalar mode, `p0..p7`, exact two-register sequential vector lists, and `movprfx` incompatibility; risks are diagnostic-message churn and aliasing changes.
