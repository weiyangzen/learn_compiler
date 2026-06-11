# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/addha-u64.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addha-u64.s`
Positive counterpart for `addha` on `.d` tiles under `+sme-i16i64`, covering the larger valid tile range `za0..za7`. The file verifies that the extension-specific feature gate is enforced independently of plain `+sme`. Integration role is encoder/decoder coverage for the 64-bit accumulate variant.
