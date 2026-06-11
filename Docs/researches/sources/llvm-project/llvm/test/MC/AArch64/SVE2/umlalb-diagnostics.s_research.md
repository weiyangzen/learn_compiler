# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/umlalb-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umlalb-diagnostics.s`
Purpose: diagnostics for unsigned widening multiply-accumulate-long bottom `umlalb`, in both vector and indexed-lane forms. It checks indexed source register range, lane bounds, legal widening width combinations, and rejects predicated `movprfx` before either form.
