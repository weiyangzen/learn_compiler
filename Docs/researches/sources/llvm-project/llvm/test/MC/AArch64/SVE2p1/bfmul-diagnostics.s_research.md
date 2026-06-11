# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmul-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmul-diagnostics.s`
Negative test for `bfmul`. It checks restricted merging predicates, rejects `/z`, enforces `.h` element widths, and validates the movprfx hazard for unpredicated forms.

Integration role: parser and adjacency-rule coverage for BF16 multiply. Risk/study note: this family distinguishes allowed unpredicated `movprfx zN, zM` from hazardous predicated `movprfx`.
