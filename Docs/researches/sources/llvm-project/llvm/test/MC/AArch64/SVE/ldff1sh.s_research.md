# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sh.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sh.s`
Positive SVE-only `ldff1sh` regression. Visible legal results are `.s` and `.d`, with base, scalar+scalar `lsl #1`, scalar+vector `uxtw`/`sxtw #1`, and vector+immediate `#62`; exact encodings and feature-gating checks make it a narrow but important MC conformance test.
