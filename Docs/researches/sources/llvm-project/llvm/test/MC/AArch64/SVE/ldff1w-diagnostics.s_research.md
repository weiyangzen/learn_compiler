# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1w-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1w-diagnostics.s`
Negative diagnostics for `ldff1w`. It rejects `.b/.h`, restricts predicates to `p0..p7`, requires scalar+scalar `lsl #2`, enforces scalar+vector `uxtw`/`sxtw #2` for `.s` and `lsl|uxtw|sxtw #2` for `.d`, constrains vector+immediate indices to multiples of 4 in `[0, 124]`, and rejects `movprfx`.
