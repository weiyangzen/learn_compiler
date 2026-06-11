# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sh-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sh-diagnostics.s`
Negative diagnostics for signed-halfword first-fault loads. It rejects `.h` results, restricts predicates, requires scalar+scalar `lsl #1`, validates scalar+vector `#1` shifts, constrains vector+immediate indices to even values in `[0, 62]`, and rejects `movprfx` sequencing.
