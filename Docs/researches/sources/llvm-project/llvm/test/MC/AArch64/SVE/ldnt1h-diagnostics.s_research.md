# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1h-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1h-diagnostics.s`
Negative diagnostics for non-temporal halfword loads `ldnt1h`. It constrains `mul vl` offsets to `[-8, 7]`, allows only `.h` results, requires `p0..p7`, rejects malformed vector-list syntax, and flags `movprfx` before the scalar+scalar `lsl #1` form; as shown here, this file is purely parser/diagnostic coverage with no positive companion in the prompt.
