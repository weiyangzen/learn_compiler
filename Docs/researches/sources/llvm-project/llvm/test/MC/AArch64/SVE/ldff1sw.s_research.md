# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sw.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sw.s`
Positive SVE-only coverage for `ldff1sw`. It validates base and alias forms, scalar+scalar `lsl #2`, scalar+vector `.d` with `lsl/uxtw/sxtw #2`, and vector+immediate `#124`; integration-wise it protects the sign-extending first-fault word-load encoding path.
