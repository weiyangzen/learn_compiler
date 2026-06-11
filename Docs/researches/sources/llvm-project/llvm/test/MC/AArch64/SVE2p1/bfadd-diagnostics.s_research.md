# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfadd-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfadd-diagnostics.s`
Negative test for BFloat16 `bfadd`. It checks restricted predicates (`p0..p7`, merging only), element-width constraints to `.h`, and the movprfx unpredictability rule for the unpredicated form after predicated `movprfx`.

Integration role: operand and hazard validation for `+sve-b16b16` instructions. Study note: this family is feature-gated by `sve-b16b16` even when assembled under `+sve2` or `+sme2`.
