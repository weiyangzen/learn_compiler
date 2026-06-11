# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1h-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1h-diagnostics.s`
Negative diagnostics for `ldff1h`. It rejects `.b`, restricts predicates, requires scalar+scalar `lsl #1`, validates scalar+vector `#1` shift/extend forms, constrains vector+immediate indices to even values in `[0, 62]`, and checks `movprfx` unpredictability.
